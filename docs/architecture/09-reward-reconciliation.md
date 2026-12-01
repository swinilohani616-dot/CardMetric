# Part 9: Reward Verification and Reconciliation

Covers section 15. (Module M4, the product's main differentiating hypothesis.)

---

## 15. Reward Reconciliation Architecture

### 15.1 Purpose and stance

The engine compares what a purchase **should** have earned under the rules in force on its date with what the user **reports** was credited. It then tries to explain any difference *using the same deterministic rules engine*.

It never says "the bank made an error". The strongest statement it makes is "Our model of this card's published terms doesn't explain this difference", together with what the user can ask their bank.

### 15.2 Lifecycle and statuses

```mermaid
stateDiagram-v2
    [*] --> AWAITING_REWARDS: purchase recorded, prediction saved
    AWAITING_REWARDS --> AWAITING_REWARDS: posting window passes (overdue flag set)
    AWAITING_REWARDS --> MATCHED: actual within tolerance of expected
    AWAITING_REWARDS --> EXPLAINED_DIFFERENCE: a hypothesis with confirmed or unknowable premise reproduces actual
    AWAITING_REWARDS --> INSUFFICIENT_INFORMATION: premise must be asked, or several hypotheses fit, or facts missing
    AWAITING_REWARDS --> NEEDS_INVESTIGATION: facts complete, window elapsed, nothing explains it
    AWAITING_REWARDS --> INVALIDATED_BY_REFUND: full refund or reversal
    INSUFFICIENT_INFORMATION --> EXPLAINED_DIFFERENCE: user confirms the premise
    INSUFFICIENT_INFORMATION --> NEEDS_INVESTIGATION: user rejects the premise and facts are complete
    NEEDS_INVESTIGATION --> MATCHED: bank posts the missing rewards (new actual entry)
    NEEDS_INVESTIGATION --> EXPLAINED_DIFFERENCE: new fact supplied (e.g. MCC from statement)
    MATCHED --> INVALIDATED_BY_REFUND: later full refund
    EXPLAINED_DIFFERENCE --> INVALIDATED_BY_REFUND: later full refund
    MATCHED --> AWAITING_REWARDS: partial refund creates revised expectation
```

| Status | Meaning (user-facing wording) | Exit |
|---|---|---|
| `AWAITING_REWARDS` | "Rewards are expected by {date}." `overdue = true` after the window: "Rewards haven't been recorded yet. Did they post?" | Actual entered, refund |
| `MATCHED` | "You received what the card's terms say you should." | Refund |
| `EXPLAINED_DIFFERENCE` | "You received {x} instead of {y}. The likely reason: {cause}." `confidence` = CONFIRMED (premise known) or PROBABLE (premise unknowable, e.g. MCC) | New facts |
| `NEEDS_INVESTIGATION` | "Our model of the card's published terms doesn't explain this difference. You may want to ask your bank." Plus a query template | New actual or new fact |
| `INSUFFICIENT_INFORMATION` | "We need one more detail to check this" (questions), or "We can't attribute statement-level points to individual purchases" | Answer, or more data |
| `INVALIDATED_BY_REFUND` | "This purchase was refunded, so rewards are not expected (and may be reversed)." | none |

Every reconciliation run **appends** a row to `reward_reconciliations`. The UI shows the latest row and keeps the history.

### 15.3 How predictions are saved

| Prediction kind | Created when | Rule version used | Purpose |
|---|---|---|---|
| `AT_RECOMMENDATION` | The transaction is linked to a `purchase_result` | The version used for the recommendation (copied by reference, with the same trace) | What we *told* the user |
| `AT_TRANSACTION` | The purchase is recorded | The version valid on the **transaction date** (or posting date, per rule), current knowledge | The baseline for verification |
| `REVISED_FACTS` | User edits amount, date, payment mode, or provides an MCC | same rule as above | Updated facts |
| `REVISED_CAP_ALLOCATION` | An earlier-dated transaction in the same cap period is recorded later | same | Fair cap allocation |
| `REVISED_ADJUSTMENT` | Partial refund | same | Lower expectation |
| `REVISED_RULE_CORRECTION` | An analyst publishes a correction or a late-discovered change covering the transaction date | the new version | Shown *next to* the original. Never replaces it |

Rows are immutable. "Current" means the latest row (`ORDER BY created_at DESC LIMIT 1`). Each row stores: `rule_version_id`, `known_at`, expected/worst/best quantities, a `components` JSON (per `rule_key`: quantity, posting window, cap consumed), `assumptions`, and `trace_id`.

### 15.4 How rule versions are preserved, and why historical predictions are never recalculated with new rules

1. **Valid time decides which rules apply.** A December transaction is evaluated with the version whose `valid_period` contains its December date. Versions that start in January can never be selected for it, because the lookup is by date, not by "latest".
2. **Knowledge time is recorded, not hidden.** Each prediction stores `known_at`. If we later correct the December rules, the original prediction (and its trace) stays as it was. A `REVISED_RULE_CORRECTION` prediction is added, and the report says: "We corrected our data for this card on {date}. Under the corrected rules you should have received {y}."
3. **The engine version is recorded.** Each trace stores `engine_version`. CI re-runs a sample of stored inputs and checks that the trace hashes still match (Section 20). A semantic engine change bumps the major version, and is noted in reconciliations that compare predictions across engine versions.
4. **Recommendation-time rules ≠ transaction-time rules** is a normal case (Section 13, E4). It is reported, not hidden.

### 15.5 How actual rewards are recorded

| Path | UI | Stored as |
|---|---|---|
| Per transaction | "How many points did this purchase earn?" with optional components (base / bonus / cashback) and credit date | `actual_rewards` rows with `transaction_id` |
| Per statement | "Points credited on your {card} statement ending {date}" | `statement_reward_summaries` + `actual_rewards` with `statement_summary_id` |
| Reversals | "Points were reversed" (negative quantity) | `actual_rewards.quantity < 0`, `component_hint = REVERSAL` |
| OCR of a statement or app screenshot (Phase 5) | The user confirms every extracted number | `evidence = USER_CONFIRMED_OCR` |

Validation:
- Quantity ≤ 1,000,000.
- Unit must match the card's program.
- The credit date must not be before the transaction date. A future credit date is allowed only within 7 days.
- A duplicate (same quantity, same date, same transaction) asks the user to confirm.

### 15.6 How calculations are repeated

```python
def expected_for(txn, at: datetime) -> Prediction:
    rs = knowledge.rule_set(txn.card.product_id, effective_date(txn), known_at=at)   # valid-time lookup
    ctx = TransactionContext.from_transaction(txn,
            cap_usage=cap_usage_before(txn, rs),               # other recorded txns in the cap period, ordered
            user_facts=snapshot_facts(txn.user, at))
    per_mode = {m: rewards_engine.evaluate(rs, ctx, m) for m in Mode}
    return Prediction.build(rs, ctx, per_mode, known_at=at)

def cap_usage_before(txn, rs) -> dict[str, CapUsage]:
    # deterministic order: (transaction_date, created_at, id). Posting-order allocation is tested as a hypothesis.
    peers = transactions_in_period(txn.user_card, rs.caps, txn.transaction_date)
    return accumulate(peers, until=txn)
```

### 15.7 Identifying discrepancies

- Compare by reward unit (points, cashback, merchant balance) and, where the user gave components, by component.
- **Tolerance** = 1 unit per contributing earn rule (points) or ₹1 per contributing rule (cashback). This covers rounding at statement level. Larger rounding differences are tested as `ALT_ROUNDING`.
- **Range check:** if actual ∈ [worst − tol, best + tol], the difference is caused by a known unknown (Prime membership, cap usage, MCC). The engine finds *which* unknown reproduces the actual value.

### 15.8 Hypothesis library

Each hypothesis is a deterministic re-run of the rules engine with **one** changed premise. Its *premise status* drives the outcome:
- CONFIRMED: the user has stated it, or it is in the data.
- ASKABLE: the user can tell us.
- UNKNOWABLE: e.g. the MCC.
- REFUTED.

| Code | Changed premise | Re-computation | Premise status |
|---|---|---|---|
| `BONUS_PENDING` | Bonus posts later than base | Expected = posted components only. Is the window still open? | Time-based → stays AWAITING |
| `CAP_REACHED` | More cap usage this period than recorded | Solve implied prior usage u = cap − (actual − non-capped components). Plausible if u ≥ recorded usage | ASKABLE ("Did you spend about ₹X or more at …?") |
| `ALT_CAP_INTERPRETATION` | Cap applies to total accelerated points, not the bonus (or the reverse) | Re-run with the alternative cap semantics | Analyst signal. Repeated matches across users justify a correction |
| `CAP_POSTING_ORDER` | Bank allocates caps in posting order | Re-allocate using posting dates if known | ASKABLE (posting dates) |
| `BASE_ONLY` | Accelerated conditions not met (merchant or MCC didn't qualify, payment via an aggregator) | All conditional earn rules FALSE | UNKNOWABLE unless `reported_mcc` → PROBABLE |
| `EXCLUDED` | Transaction fell into an excluded category | Earn = 0 for the excluded rules | ASKABLE if txn type (gift card, wallet load), else UNKNOWABLE |
| `ALT_ROUNDING` | Different rounding (pro-rata vs blocks, aggregation per statement) | Recompute | Analyst signal |
| `REWARD_BASE_GROSS` | Reward computed on the pre-discount amount | Recompute | Analyst signal |
| `REFUND_METHOD` | Different reversal method for a partial refund | RECOMPUTE_NET vs PRO_RATA vs FULL_REVERSAL | Analyst signal |
| `RULE_VERSION_BOUNDARY` | Posting date crossed a version boundary | Evaluate with the adjacent version | ASKABLE (posting date) |
| `EMI_CONVERSION` | Purchase converted to EMI afterwards | Earn 0, or a clawback | ASKABLE |
| `WRONG_VARIANT` | User holds a different variant (network) of the card | Evaluate sibling variants | ASKABLE |
| `AMOUNT_MISMATCH` | Charged amount differs (offer not applied, partial capture) | Solve for the amount that reproduces the actual value | ASKABLE |
| `UNMODELLED_PROMOTION` | Actual > best: a bank promotion we don't track | none | Analyst signal (data quality) |

### 15.9 Decision algorithm

```python
def reconcile(txn: Transaction, today: date) -> Reconciliation:
    pred = current_prediction(txn)
    actual = sum_actuals(txn)                                   # by unit, includes reversals
    if txn.status == "FULLY_REFUNDED":
        note = "POINTS_MAY_BE_REVERSED" if actual.total > 0 else None
        return emit(INVALIDATED_BY_REFUND, notes=[note])
    if actual.is_empty():
        return emit(AWAITING_REWARDS, overdue=today > pred.expected_post_by)

    tol = tolerance(pred)
    if abs(actual.total - pred.expected) <= tol:
        return emit(MATCHED, confidence=CONFIRMED)

    pending = [c for c in pred.components if c.post_by >= today and not c.reported]
    if pending and abs(actual.total - pred.expected_excluding(pending)) <= tol:
        return emit(AWAITING_REWARDS, causes=["BONUS_PENDING"])     # partial posting

    results = [h.evaluate(txn, pred, actual) for h in HYPOTHESES]   # deterministic, all recorded
    fits = [r for r in results if abs(r.value - actual.total) <= tol and r.premise != REFUTED]

    if len(fits) == 1:
        h = fits[0]
        if h.premise == CONFIRMED:  return emit(EXPLAINED_DIFFERENCE, causes=[h.code], confidence=CONFIRMED)
        if h.premise == UNKNOWABLE: return emit(EXPLAINED_DIFFERENCE, causes=[h.code], confidence=PROBABLE)
        if h.premise == ASKABLE:    return emit(INSUFFICIENT_INFORMATION, causes=[h.code + "_POSSIBLE"],
                                                confidence=PROBABLE, questions=[h.question])
    if len(fits) > 1:
        return emit(INSUFFICIENT_INFORMATION, causes=[f.code + "_POSSIBLE" for f in fits],
                    questions=disambiguating_questions(fits))
    if actual.total > pred.best + tol:
        return emit(NEEDS_INVESTIGATION, causes=["UNMODELLED_PROMOTION"], severity="INFO")   # more than expected
    if facts_complete(txn) and today > pred.expected_post_by:
        return emit(NEEDS_INVESTIGATION, causes=["UNEXPLAINED_SHORTFALL"], bank_query=template(txn, pred, actual))
    return emit(INSUFFICIENT_INFORMATION, questions=missing_fact_questions(txn))
```

`facts_complete(txn)` requires all of the following:
- card variant confirmed;
- charged amount and date confirmed;
- payment mode confirmed;
- no unrecorded refund (the user answers "no refunds" on the actual-entry form);
- every rule's conditions are either independent of the MCC or the MCC was reported;
- cap usage confirmed, or caps not binding.

### 15.10 Delayed posting, exclusions and refunds

- **Delayed posting:** each earn component has `posting_lag_days_min/max` from its rule. For example, Amazon Pay ICICI credits rewards "within 2 working days after the billing cycle" (official terms). The status stays `AWAITING_REWARDS` until the latest window closes, then turns `overdue`. Reminder emails (with the REWARD_REMINDERS consent) are sent at `expected_post_by + 2 days`.
- **Exclusions:** if the prediction already applied an exclusion, expected = 0 and an actual of 0 is MATCHED. If the user reports points for an excluded transaction, `ALT_EXCLUSION_SCOPE` is an analyst signal, and the status is NEEDS_INVESTIGATION with severity INFO.
- **Refunds:**
  - A full refund → `INVALIDATED_BY_REFUND`.
  - A partial refund → a `REVISED_ADJUSTMENT` prediction using the rule's `refund_reversal_method`. Other methods are tested as `REFUND_METHOD`.
  - Example (Regalia Gold, ₹15,000 → 75 blocks × 5 = 375 RP, partial refund ₹4,500):
    - RECOMPUTE_NET on ₹10,500 → 52 blocks → **260 RP**.
    - PRO_RATA reversal 375 × 4,500 / 15,000 = 112.5 → floor 112 → **263 RP**.
  - If the user reports 263, the result is `EXPLAINED_DIFFERENCE` (REFUND_METHOD), and an analyst task is opened to confirm HDFC's method.
- **EMI clawback:** Amazon Pay ICICI's terms say rewards are clawed back if the purchase is converted to EMI. A negative actual entry after a MATCHED status triggers `EMI_CONVERSION` (ASKABLE).

### 15.11 Statement-level reconciliation

Many banks show points per statement, not per purchase. For a `statement_reward_summary` covering a cycle:

1. Collect the recorded transactions on that card whose expected posting falls in the cycle.
2. Expected (group) = Σ current predictions (expected, worst, best). Run the same decision algorithm at group level. Hypotheses run per group (for example, a cap reached across the group).
3. If the group is MATCHED, each transaction gets MATCHED with cause `AGGREGATE_MATCH`.
4. If the group has a difference, transactions get INSUFFICIENT_INFORMATION (`NOT_ATTRIBUTABLE`). The exception is when exactly one transaction's hypotheses can explain the whole difference. That one gets the group's status, with confidence PROBABLE.
5. **Unrecorded purchases** make group comparisons unreliable. The form asks "Did you record every purchase on this card this cycle?" If the answer is No, the group result is INSUFFICIENT_INFORMATION with "statement includes purchases we don't know about".

### 15.12 When verification is reliable, and when it must be marked uncertain

| Reliable (can reach MATCHED / EXPLAINED-CONFIRMED / NEEDS_INVESTIGATION) | Must be marked uncertain |
|---|---|
| Rewards attributable to this transaction | Only statement totals, with unrecorded purchases in the cycle |
| Card variant and network confirmed | Variant unsure (Visa vs RuPay version) |
| Charged amount, date and payment mode confirmed | Split tender. Amount unsure |
| No MCC-dependent condition, or MCC reported from the statement | Accelerated or exclusion rules depend on an unknown MCC |
| Caps not binding, or cap usage confirmed | Caps binding with unrecorded spend in the period |
| Posting window elapsed | Window still open (bonus may post later) |
| Rule version verified (HIGH confidence), no relevant unmodelled term | Rules stale, LOW confidence, relevant unmodelled terms (milestones, registration-based promos) |
| No refunds, or refunds recorded | Possible unrecorded refunds or EMI conversion |

### 15.13 Example reconciliation report

**Transaction:** 10 December 2026, Myntra (a Regalia Gold 5X partner per the official terms), ₹3,200, Card A (HDFC Regalia Gold), full payment. Statement day 15.

**Prediction `AT_TRANSACTION`:** rule version v5 (valid from 15 May 2026). No other partner spend recorded in December.

| Component | Calculation | Expected | Worst | Best | Expected posting |
|---|---|---|---|---|---|
| `base_earn` | floor(3,200 / 200) = 16 blocks × 5 | 80 | 80 | 80 | by 15 Jan 2027 |
| `partner_bonus` | 16 × 20, cap 5,000 per month, recorded usage 0 | 320 | 0 (cap may be used by unrecorded spend) | 320 | by 15 Jan 2027 [Assumption: same statement] |
| **Total** | | **400** | 80 | 400 | |

**Actual entered on 20 January 2027:** 250 points.

**Hypotheses evaluated**

| Hypothesis | Value | Fits 250? | Premise |
|---|---|---|---|
| Expected (all as predicted) | 400 | ✗ | n/a |
| `BONUS_PENDING` (window closed 15 Jan) | 80 | ✗ | window closed |
| `BASE_ONLY` | 80 | ✗ | n/a |
| `EXCLUDED` | 0 | ✗ | n/a |
| `ALT_ROUNDING` (pro-rata 3,200 × 25 / 200) | 400 | ✗ | n/a |
| `CAP_REACHED`: implied prior bonus usage = 5,000 − (250 − 80) = 4,830 RP ⇒ ≈ 242 blocks ⇒ ≈ **₹48,400** of other partner spend in December | 250 | ✓ | ASKABLE |
| `ALT_CAP_INTERPRETATION` (cap on total 5X points) | 250 if prior 5X usage ≈ 4,830 + … (also cap-driven) | ✓ (same premise family) | ASKABLE |
| `WRONG_VARIANT` | no sibling variant published | n/a | n/a |

**Result**

```json
{
  "status": "INSUFFICIENT_INFORMATION",
  "cause_codes": ["CAP_REACHED_POSSIBLE"],
  "confidence": "PROBABLE",
  "expected_qty": "400.0000", "actual_qty": "250.0000", "difference": "-150.0000", "tolerance": "2.0000",
  "rule_version": {"card": "hdfc-regalia-gold-visa", "version": 5, "valid_from": "2026-05-15",
                   "last_verified_on": "2026-11-20"},
  "pending_questions": [{
    "id": "q_cap_prior_spend",
    "text": "Did you spend about ₹48,400 or more at Myntra, Nykaa, Reliance Digital or Marks & Spencer with this card earlier in December?",
    "answers": ["YES", "NO", "NOT_SURE"]
  }],
  "report": {
    "headline": "You received 250 points; we expected 400.",
    "most_likely_cause": "This card's 5X bonus is capped at 5,000 points a month. If you made other partner purchases in December that you haven't recorded, the cap explains exactly this difference.",
    "what_we_checked": ["monthly 5X cap", "excluded categories", "rounding", "rule changes near this date", "refunds"],
    "sources": [{"title": "Regalia Gold reward points T&Cs", "verified_on": "2026-11-20"}]
  }
}
```

**What happens next**

| User answer | New status | Message |
|---|---|---|
| **Yes** | `EXPLAINED_DIFFERENCE`, cause `CAP_REACHED`, confidence CONFIRMED | "Explained: the monthly 5X cap was reached. Tip: recording those purchases makes future predictions exact." |
| **No** (and the other facts are confirmed) | `NEEDS_INVESTIGATION`, cause `UNEXPLAINED_SHORTFALL` | "Our model of the published terms doesn't explain the 150-point difference." Bank query template: *"On 10 Dec 2026 I paid ₹3,200 at Myntra with my HDFC Regalia Gold credit card. Under the card's published terms (5X at Myntra) I expected 400 reward points, but 250 were credited. Could you explain how the points were calculated?"* |
| **Not sure** | stays `INSUFFICIENT_INFORMATION` | "Most likely cause: the monthly 5X cap. We can't confirm it without your other December purchases." |

### 15.14 Back-dated entries and cap fairness

If the user records an earlier-dated purchase in a period that has already been predicted, the service recomputes cap allocation for every *later* transaction in that period. It inserts `REVISED_CAP_ALLOCATION` predictions only where the numbers change, and then re-runs reconciliation for any affected transaction that already has actuals. This happens inside one database transaction, with an advisory lock on `(user_card_id, cap period)` so that concurrent edits can't interleave.
