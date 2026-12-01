# Part 7: Purchase Optimization Engine

Covers section 13. This is the heart of the product.

> **About the numbers in this section.** The three cards' earn rates, caps, exclusions and redemption values follow the issuers' **official published terms as retrieved on 1 December 2026** (see [appendix-sources.md](appendix-sources.md) §C). They are simplified, and an analyst must re-verify them before production use. The **merchant offers (O1, O2), the EMI interest rate and processing fee, and the MCC evidence are hypothetical**, invented to exercise the engine. Production values come only from published, human-verified rule versions.

---

## 13. Purchase Optimization Algorithm

### 13.1 Goals and invariants

| Invariant | How it is guaranteed |
|---|---|
| **Deterministic**: same inputs, same outputs, byte for byte | Pure functions. No clock, no randomness, no I/O. Canonical ordering of every collection (by `rule_key`, offer id, card slug). `input_hash` and `trace_hash` stored. Re-run tests in CI |
| **Exact money** | `Decimal` only. A float anywhere in `engines/` fails a lint rule |
| **Never invents data** | Missing rule, offer or fact → UNKNOWN or UNSUPPORTED, never a default number. User-asserted offers are labelled as such |
| **Conservative by default** | Unknowns resolve *against* the user in the expected case. Unlisted offer pairs are treated as not stackable |
| **Explainable** | Every number in the output is produced by a trace step that names its rule, source citation and inputs |
| **Total** | Every option gets an outcome: a result, INELIGIBLE (with reason) or UNSUPPORTED (with reason). Nothing silently disappears |
| **Commercially neutral** | The ranking function's inputs contain no commercial fields (unit test on the signature) |

### 13.2 Inputs and domain model

```python
# engines/rules/model.py (abridged). All models are frozen Pydantic v2 models.
class MerchantContext(BaseModel):
    merchant_id: UUID | None
    channel_type: Literal["ONLINE", "OFFLINE_POS", "UPI", "ISSUER_PORTAL"] | None
    category_keys: frozenset[str]             # e.g. {"ELECTRONICS", "SMARTPHONES"}
    mcc_candidates: tuple[MccEvidence, ...]   # (mcc, confidence), sorted

class TransactionContext(BaseModel):
    amount: Decimal                           # pre-discount price
    txn_date: date                            # IST calendar date
    merchant: MerchantContext
    payment_mode: Literal["FULL", "NO_COST_EMI", "STANDARD_EMI"]
    emi_tenure_months: int | None
    rail: Literal["CARD", "UPI"] = "CARD"
    txn_type: str = "PURCHASE"
    user_facts: Mapping[str, FactValue]       # missing key = unknown
    cap_usage: Mapping[str, CapUsage]         # cap_key -> (used_qty, is_confirmed)
    offer_usage: Mapping[UUID, int | None]    # None = unknown

class RuleSet(BaseModel):                     # one published card_rule_version, fully loaded
    version_id: UUID; content_hash: str; valid_from: date; valid_to: date | None
    earn_rules: tuple[RewardRule, ...]; exclusion_rules: tuple[RewardRule, ...]
    caps: Mapping[str, RewardCap]; merchant_sets: Mapping[str, frozenset[UUID]]
    mcc_sets: Mapping[str, MccRangeSet]; fee_rules: tuple[FeeRule, ...]
    redemption_options: tuple[RedemptionOption, ...]
    unmodelled_terms: tuple[UnmodelledTerm, ...]; last_verified_on: date

class Mode(StrEnum):
    EXPECTED = "EXPECTED"   # best available evidence; remaining unknowns resolved against the user
    WORST = "WORST"         # every unknown resolved against the user
    BEST = "BEST"           # every unknown resolved in the user's favour (never applied to unverified offer stacking)
```

### 13.3 Three-valued logic and fact resolution

Every condition evaluates to `Tri.TRUE`, `Tri.FALSE` or `Tri.UNKNOWN` (Kleene logic):

| AND | TRUE | UNKNOWN | FALSE |
|---|---|---|---|
| **TRUE** | TRUE | UNKNOWN | FALSE |
| **UNKNOWN** | UNKNOWN | UNKNOWN | FALSE |
| **FALSE** | FALSE | FALSE | FALSE |

`REQUIRE_NOT` negates: NOT TRUE = FALSE, NOT FALSE = TRUE, NOT UNKNOWN = UNKNOWN.

**MCC conditions** are evaluated over the candidate set that the mode allows. EXPECTED uses evidence at CONFIRMED or LIKELY level. WORST and BEST use every candidate, including POSSIBLE. If the condition is TRUE for every allowed candidate the result is TRUE, if FALSE for every one it is FALSE, and otherwise UNKNOWN. If there are no allowed candidates, the result is UNKNOWN. So an MCC-based exclusion that *no* plausible MCC triggers is a definite FALSE, and uncertainty only appears when it matters.

**Resolving a rule-level UNKNOWN** depends on the mode and on the *polarity* of the rule (does TRUE help or hurt the user?):

| Rule type | Polarity of TRUE | EXPECTED | WORST | BEST |
|---|---|---|---|---|
| Earn rule | helps | not applied | not applied | applied |
| Exclusion rule | hurts | applied (excluded) | applied | not applied |
| Offer eligibility | helps | not applied | not applied | applied |
| Fee condition | hurts | fee charged | fee charged | not charged |

**Fact policies per unknown.** Everything an unknown touches is recorded in the trace as an assumption.

| Unknown | EXPECTED | WORST | BEST | User can answer? |
|---|---|---|---|---|
| MCC | evidence at LIKELY or above | all candidates | all candidates | Rarely (only from a past statement) |
| User fact (e.g. Prime membership) | stored `user_facts`, else UNKNOWN | UNKNOWN | UNKNOWN | **Yes** |
| Period cap usage | recorded transactions + user override | headroom = 0 unless the user confirmed usage | recorded + override | **Yes** ("bonus points earned this month") |
| Once-per-card offer usage | assume unused (assumption flagged) | used | unused | **Yes** |
| Unlisted offer pair | not stackable | not stackable | not stackable | No (a data question for admins) |
| Statement cycle day | calendar month | calendar month | calendar month | Yes (stored on the card) |
| Enrolment or portal channel | UNKNOWN | UNKNOWN | UNKNOWN | **Yes** |

### 13.4 Pipeline overview

```mermaid
flowchart LR
    A["Scenario"] --> B["Context builder"]
    B --> C["Option generator: card x mode x offer set"]
    C --> D["Per option x mode: offers -> charged amount -> fees -> earn -> caps -> valuation"]
    D --> E["Option result: expected / worst / best + confidence"]
    E --> F["Dominance pruning"]
    F --> G["Rank x3"]
    G --> H["Sensitivity: decision-critical facts"]
    H --> I["Trace + response"]
```

### 13.5 How each concept is modelled

| Concept | Model | Engine behaviour |
|---|---|---|
| **Standard reward rate** | `EARN` rule, `rate_semantics=TOTAL`, `min_txn_amount` where the issuer states one | Applies unless excluded |
| **Accelerated rate** | `EARN` rule, usually `INCREMENTAL` on top of base, with conditions (merchant set, category, channel) and a `cap_id`. The analyst records how the bank's wording ("5X", "10X") was translated, citing it | INCREMENTAL rules add. TOTAL rules in one exclusive group compete, and the highest priority wins. **Cap overflow**: if a TOTAL rule in an exclusive group is capped, the uncovered part of the base (whole blocks) is evaluated against the next rule in the group |
| **Merchant-specific reward** | `MERCHANT_IN_SET` condition with a versioned merchant set | The merchant must resolve to a set member |
| **Reward caps** | `reward_caps` row (unit POINTS / CASHBACK / SPEND, period), referenced by one or more rules | Headroom = cap − usage in the period (mode policy). Spend caps limit the reward base. Point caps limit the reward. Shared caps are consumed in priority order |
| **Per-transaction cap** | `per_txn_cap` on the rule | `min(raw, per_txn_cap)` before period caps |
| **Minimum spend** | `min_txn_amount` on the rule, or an `AMOUNT_AT_LEAST` condition with an explicit basis | Compared against the declared basis (pre-discount or charged) |
| **Exclusions** | `EXCLUSION` rule with conditions (MCC set, category, txn type, rail, payment mode) and `excludes_rule_keys` | Evaluated before earn. TRUE removes the listed earn rules. UNKNOWN is resolved by mode (13.3) |
| **MCC conditions** | `MCC_IN_SET` with range sets | Candidate-set evaluation (13.3) |
| **Instant discounts** | `merchant_offers` with `offer_type=INSTANT_DISCOUNT`, PERCENT/FLAT, `max_benefit`, `min_txn_amount` + basis | Reduces the amount charged |
| **Cashback** | Card cashback = `EARN` rule with `reward_unit` CASHBACK_INR or MERCHANT_BALANCE_INR. Offer cashback = `POSTED_CASHBACK` offer | Card cashback follows rounding and caps. Offer cashback is computed on the stated basis and capped at `max_benefit` |
| **Point valuation** | Section 14 | ₹/point from the user's profile |
| **Fees** | `card_fee_rules` (TXN_PERCENT, TXN_FLAT, SURCHARGE, EMI_PROCESSING, EMI_INTEREST_APR, FOREX_MARKUP) with conditions. GST from `tax_rates` on the transaction date | Fees at payment are added to the payable amount. EMI costs are added to the effective cost |
| **EMI** | Payment mode + the card's `EMI_INTEREST_APR` and `EMI_PROCESSING` + `NO_COST_EMI` offers (interest discounted upfront) | Amortisation schedule in `Decimal`. GST on each month's interest. Rewards on EMI only if the rules allow it |
| **Offer compatibility** | `offer_compatibility` pairs. Default MUTUALLY_EXCLUSIVE | Options = maximal compatible sets **plus the empty set** |
| **Conflicting promotions** | Card level: `exclusive_group` + `priority`. Offer level: compatibility + `card_rewards_policy` (REWARDS_ON_NET / GROSS / NO_CARD_REWARDS) | Competing options are evaluated separately and ranked. Dominated options are pruned |
| **Rule version per date** | `RuleSet` chosen by transaction date ∈ `valid_period` (or posting date when `applies_by = POSTING_DATE`, estimated with an assumption) | Unsupported date → UNSUPPORTED |

### 13.6 Detailed pseudocode

```python
def optimize(scenario: Scenario, deps: Deps) -> OptimizationOutput:
    ctx0 = build_context(scenario, deps.merchants)                 # merchant -> channel, categories, MCC candidates
    options: list[OptionResult] = []
    for card in sorted(scenario.cards, key=lambda c: c.slug):
        rs = deps.knowledge.rule_set(card.product_id, scenario.purchase_date, known_at=scenario.known_at)
        if rs is None:
            options.append(OptionResult.unsupported(card, reason="NO_RULES_FOR_DATE")); continue
        offers = deps.offers.candidates(ctx0, card, scenario.purchase_date, user=scenario.user_id)
        for mode in payment_modes_for(card, rs, scenario):          # FULL, NO_COST_EMI(t), ...
            ctx = ctx0.with_payment(mode).with_usage(deps.usage_for(card, rs, scenario))
            if hard_ineligible(rs, ctx):                           # e.g. EMI not offered by this card
                options.append(OptionResult.ineligible(card, mode, reason=...)); continue
            for offer_set in compatible_offer_sets(offers, ctx):    # includes frozenset()
                options.append(evaluate_option(card, rs, ctx, offer_set, scenario.valuation))
    options = prune_dominated(options)                              # within the same card + mode
    rankings = rank_all(options)
    critical = sensitivity(options, rankings, scenario, deps)       # decision-critical questions
    return OptimizationOutput(options, rankings, critical)


def evaluate_option(card, rs, ctx, offer_set, valuation) -> OptionResult:
    per_mode = {m: evaluate_in_mode(card, rs, ctx, offer_set, valuation, m) for m in Mode}
    return OptionResult.from_modes(card, rs, ctx, offer_set, per_mode,
                                   confidence=confidence(per_mode, rs, ctx))


def evaluate_in_mode(card, rs, ctx, offer_set, valuation, mode) -> ModeResult:
    t = TraceBuilder(mode)
    # 1. Offers: an offer counts only if its conditions resolve TRUE in this mode
    applied = []
    for o in sorted(offer_set, key=lambda o: o.id):
        tri = eval_conditions(o.conditions, ctx, mode, t)
        ok = resolve(tri, polarity=HELPS, mode=mode)
        ok = ok and usage_available(o, ctx, mode)                   # once-per-card etc.
        ok = ok and meets_minimum(o, ctx)                           # basis-aware
        t.offer(o, tri, ok)
        if ok: applied.append(o)
    instant = sum(instant_benefit(o, ctx) for o in applied if o.timing == "AT_CHECKOUT")   # each capped at max_benefit
    charged = ctx.amount - instant
    # 2. Fees at payment (GST per fee line, tax rate for the txn date)
    fees = evaluate_fees(rs.fee_rules, ctx, charged, mode, t)       # -> at_payment, emi_extra
    payable = charged + fees.at_payment
    # 3. Earn: exclusions first
    excluded_keys = set()
    for ex in rs.exclusion_rules:
        if resolve(eval_conditions(ex.conditions, ctx, mode, t), polarity=HURTS, mode=mode):
            excluded_keys |= set(ex.excludes_rule_keys or rs.all_earn_keys)
            t.exclusion(ex)
    rewards_blocked = any(o.card_rewards_policy == "NO_CARD_REWARDS" for o in applied)
    candidates = []
    for r in rs.earn_rules:
        if r.rule_key in excluded_keys or rewards_blocked: t.skip(r, "EXCLUDED"); continue
        if resolve(eval_conditions(r.conditions, ctx, mode, t), polarity=HELPS, mode=mode):
            candidates.append(r)
        else:
            t.skip(r, "CONDITIONS_NOT_MET")
    selected = resolve_exclusive_groups(candidates)                 # ordered by (priority desc, rule_key)
    earned = Rewards.zero()
    cap_state = CapState.from_usage(rs.caps, ctx.cap_usage, mode)   # WORST: headroom 0 unless usage confirmed
    for r in selected:
        base = reward_base(r, ctx, charged, applied)                # CHARGED / PRE_DISCOUNT / EXCL_FEES
        if r.min_txn_amount and base < r.min_txn_amount: t.skip(r, "BELOW_MINIMUM"); continue
        raw = apply_rate(base, r.rate, r.rate_basis_amount, r.rounding_method)
        raw = min(raw, r.per_txn_cap) if r.per_txn_cap is not None else raw
        granted, overflow_base = cap_state.consume(r, raw, base) if r.cap_id else (raw, Decimal(0))
        earned = earned.add(r.reward_unit, granted)
        t.earn(r, base=base, raw=raw, granted=granted, cap=cap_state.snapshot(r.cap_id))
        if overflow_base and r.exclusive_group:                     # TOTAL rule capped: remainder falls to next in group
            selected.push_fallback(r.exclusive_group, overflow_base)
    # 4. Posted offer benefits (cashback or bonus points promised by offers)
    posted = sum(posted_benefit(o, ctx, charged) for o in applied if o.timing == "POSTED_LATER")
    # 5. Valuation (Section 14)
    v = value_points(earned.points, rs.redemption_options, valuation, t)
    merchant_balance_value = earned.merchant_balance                # face value ₹1, flagged as restricted
    reward_value = earned.cashback + merchant_balance_value + posted + v.inr
    effective = payable + fees.emi_extra - reward_value
    return ModeResult(payable, instant, fees, earned, posted, v, reward_value, effective, t.steps())


def apply_rate(base, rate, basis, method) -> Decimal:
    match method:
        case "FLOOR_BLOCKS":       return floor(base / basis) * rate
        case "PRO_RATA_FLOOR":     return floor(base * rate / basis)
        case "PRO_RATA_HALF_UP":   return (base * rate / basis).quantize(Decimal(1), ROUND_HALF_UP)
        case "PRO_RATA_2DP_DOWN":  return (base * rate / basis).quantize(Decimal("0.01"), ROUND_DOWN)


def compatible_offer_sets(offers, ctx) -> list[frozenset]:
    usable = [o for o in offers if eval_hard_filters(o, ctx) is not Tri.FALSE]   # drop definite non-matches
    if len(usable) > 10:
        return greedy_sets(usable) + [frozenset()]                  # warning TOO_MANY_OFFERS
    sets = [frozenset(s) for s in powerset(usable)
            if all(stackable(a, b) for a, b in pairs(s))]           # unlisted pair => not stackable
    maximal = [s for s in sets if not any(s < t for t in sets)]
    return sorted(set(maximal) | {frozenset()}, key=canonical_key)
```

`prune_dominated`: within the same card and payment mode, drop option X if another option Y is at least as good on payable, reward value and effective cost in all three modes, and strictly better on at least one. Dominated options stay in the trace ("considered and dropped").

### 13.7 Ranking

**Three rankings**, all on EXPECTED values:

| Ranking | Sort key | Tie-breakers (in order) |
|---|---|---|
| R1 Lowest amount payable now | `amount_payable` ascending | higher confidence → lower worst-case effective cost → card slug |
| R2 Highest expected reward value | cashback + merchant balance + posted offer benefit + points value, descending | higher confidence → higher worst-case reward value → card slug |
| R3 Lowest effective purchase cost | `effective_cost` ascending | higher confidence → lower worst-case effective cost → lower payable → card slug |

UI labels (user-flow spec [§4.3](../user-flows/01-information-architecture.md)): R1 = **Best immediate price**, R2 = **Highest reward value**, R3 = **Lowest estimated effective cost** (the default tab).

**Fairness rules**
1. The same valuation profile, unknown policy, rule-knowledge time and date apply to every option.
2. Only `ELIGIBLE` and `UNCERTAIN` options are ranked. `INELIGIBLE`/`UNSUPPORTED` options are listed under the rankings with their reason. **No card the user selected is ever hidden.**
3. Each card appears at most once per ranking, using its best option for that ranking. Alternatives are expandable.
4. **Materiality:** if #1 and #2 differ by less than max(₹100, 0.1% of price), both are labelled "practically equal", and the UI does not claim a winner on that ranking.
5. **Confidence** shown next to every rank:
   - HIGH: expected = worst = best. Rules verified within the freshness window (90 days by default). No relevant unmodelled term.
   - MEDIUM: uncertainty comes only from facts the user can answer, or the spread is within 10% of the expected benefit.
   - LOW: material uncertainty from facts the user can't easily know (MCC, unrecorded cap usage), stale rules, or a relevant `MAY_DECREASE` unmodelled term.
6. **No commercial inputs.** `rank_all` takes only `OptionResult`s. A unit test asserts that the `OptionResult` schema has no affiliate, partner or commission field.

**Sensitivity analysis (decision-critical questions)**

```python
def sensitivity(options, rankings, scenario, deps) -> list[CriticalFact]:
    unknowns = sorted(collect_answerable_unknowns(options), key=lambda u: u.key)[:6]
    out = []
    for u in unknowns:
        for alt in u.alternative_values():                     # e.g. prime=True, offer_used=True
            flipped = re_evaluate(options, override={u.key: alt}, mode=Mode.EXPECTED)
            new_r3 = rank_effective_cost(flipped)
            if new_r3.winner != rankings.r3.winner:
                out.append(CriticalFact(u, alt, new_winner=new_r3.winner, question=u.question_text))
    return dedupe(out)
```

About 3 cards × 2 modes × 2 offer sets × 6 unknowns: well under 100 evaluations of microsecond-scale pure functions.

---

### 13.8 Worked example: iPhone at ₹1,50,000 on Amazon

#### 13.8.1 Rule sets used (simplified from official terms, retrieved 1 Dec 2026)

| Card | Earn rules (as modelled) | Caps | Redemption | Exclusions and other terms |
|---|---|---|---|---|
| **A: HDFC Regalia Gold** | `base_earn`: 5 RP per ₹200, FLOOR_BLOCKS, minimum transaction ₹200 (effective 15 May 2026). `partner_bonus`: +20 RP per ₹200 (5X total) at Myntra, Nykaa, Reliance Digital, Marks & Spencer. **Amazon is not a partner** | 5X portion: 5,000 RP / month (modelled as a cap on the *bonus*: analyst interpretation, cited) | Products/vouchers "up to" ₹0.35. Flights/hotels ₹0.50 (max 70% of booking). Exclusive Gold Catalogue ₹0.65. Statement credit ₹0.20 *or* ₹0.15 (**the bank's page states both**: flagged, conservative uses ₹0.15). Redemption fee ₹99 + GST per request | No RP on fuel, EasyEMI, wallet loads, rent, government |
| **B: SBI SimplyCLICK** | `base_earn`: 1 RP per ₹100. `partner_10x`: +9 per ₹100 at listed partners (Amazon **not** listed). `online_5x`: +4 per ₹100 on other online spends | 5X: 10,000 RP / calendar month (wording ambiguous: see E1) | 4 RP = ₹1 (₹0.25/RP). Redemption fee not verified: **recorded as an unmodelled term** | Wallet, fuel, rent, government, gaming excluded. EMI/Flexipay points reversed. RP expire after 24 months |
| **C: Amazon Pay ICICI** | `amazon_prime`: 5 per ₹100 on Amazon.in, requires `AMAZON_PRIME_MEMBER = true` (group `amazon`, priority 10). `amazon_std`: 3 per ₹100 (group `amazon`, priority 5). `other`: 1 per ₹100 off Amazon | none stated | Amazon Pay balance, valued at ₹1.00 face value, flagged "usable on Amazon only". Rounding to whole rupees is an [Assumption] | **No rewards on any EMI**, fuel, gold/precious metals, tax, rent; plus education, international and utility payments outside Amazon |

**Offer O1 (hypothetical, treated as VERIFIED for the example):** HDFC Bank credit cards, ₹5,000 flat instant discount on smartphones on Amazon, minimum ₹50,000 (pre-discount), full payment only, once per card per offer period, valid 25 November to 5 December 2026, `card_rewards_policy = REWARDS_ON_NET`.
**Offer O2 (hypothetical):** HDFC Bank no-cost EMI, 6 months, on smartphones on Amazon (interest discounted upfront).

Two **real ambiguities** surfaced while checking these terms. Both show why human verification and the `unmodelled_terms` mechanism exist:
- Regalia Gold's page lists two different statement-credit values.
- SimplyCLICK's 5X cap could apply to the bonus portion or to all 5X points (E1).

#### 13.8.2 Scenario

- Purchase date 2 December 2026. Amazon.in (web/app channel). Category SMARTPHONES (confirmed by the user). Price ₹1,50,000. Payment modes: FULL and NO_COST_EMI (6 months).
- MCC evidence (hypothetical): one retail MCC at LIKELY, one at POSSIBLE. No exclusion set contains either, so all MCC exclusions are a definite **FALSE**. The trace notes that the MCC uncertainty doesn't affect this result.
- User facts: Prime membership **unknown**. Nothing recorded this month on any card. Statement days unknown. Valuation profile PRACTICAL.

#### 13.8.3 Card A: Regalia Gold (full payment, with O1)

| Step | EXPECTED | WORST | BEST |
|---|---|---|---|
| O1 conditions (HDFC, FULL, smartphones, ≥ ₹50,000) | TRUE | TRUE | TRUE |
| O1 once-per-card usage | unknown → assume unused | used → not applied | unused |
| Instant discount | ₹5,000.00 | ₹0.00 | ₹5,000.00 |
| Charged = payable (no fees) | ₹1,45,000.00 | ₹1,50,000.00 | ₹1,45,000.00 |
| `base_earn`: floor(charged / 200) × 5 | 725 × 5 = **3,625 RP** | 750 × 5 = 3,750 RP | 3,625 RP |
| `partner_bonus` (Amazon not in set) | FALSE | FALSE | FALSE |
| ₹/RP Practical: 0.35 − (99 + 17.82) / 5,000 | 0.35 − 0.023364 = **₹0.326636** | same | same |
| Points value | **₹1,184.06** | ₹1,224.89 | ₹1,184.06 |
| Effective cost | **₹1,43,815.94** | ₹1,48,775.11 | ₹1,43,815.94 |

Confidence **MEDIUM**: the only uncertainty, O1 usage, is answerable.

#### 13.8.4 Card B: SimplyCLICK (full payment)

| Step | EXPECTED | WORST | BEST |
|---|---|---|---|
| Payable | ₹1,50,000.00 | ₹1,50,000.00 | ₹1,50,000.00 |
| `base_earn`: floor(150000 / 100) × 1 | 1,500 RP | 1,500 RP | 1,500 RP |
| `partner_10x` (Amazon not a partner) | FALSE | FALSE | FALSE |
| `online_5x` raw: 1,500 × 4 | 6,000 RP | 6,000 RP | 6,000 RP |
| 5X cap headroom (recorded usage 0) | 10,000 (assumes no unrecorded online spend this month) | 0 (usage not confirmed) | 10,000 |
| Total | **7,500 RP** | 1,500 RP | 7,500 RP |
| Value at ₹0.25 | **₹1,875.00** | ₹375.00 | ₹1,875.00 |
| Effective cost | **₹1,48,125.00** | ₹1,49,625.00 | ₹1,48,125.00 |

Confidence **MEDIUM**. Assumption shown: "Assumes you haven't used this month's 5X cap on other online spending."

#### 13.8.5 Card C: Amazon Pay ICICI (full payment)

| Step | EXPECTED | WORST | BEST |
|---|---|---|---|
| Payable | ₹1,50,000.00 | ₹1,50,000.00 | ₹1,50,000.00 |
| `amazon_prime` (Prime unknown) | UNKNOWN → not applied | not applied | applied |
| Group `amazon` winner | `amazon_std` 3% | `amazon_std` 3% | `amazon_prime` 5% |
| Reward (Amazon Pay balance) | **₹4,500** | ₹4,500 | ₹7,500 |
| Effective cost | **₹1,45,500.00** | ₹1,45,500.00 | ₹1,42,500.00 |

Confidence **MEDIUM** (Prime is answerable). Flag: "Paid as Amazon Pay balance, usable on Amazon only."

#### 13.8.6 Results and rankings (EXPECTED)

| Card | Payable now | Cashback / balance | Points (₹ value) | Fees | Effective cost | Confidence |
|---|---|---|---|---|---|---|
| A Regalia Gold + O1 | **₹1,45,000.00** | ₹0 | 3,625 (₹1,184.06) | ₹0 | **₹1,43,815.94** | MEDIUM |
| C Amazon Pay ICICI | ₹1,50,000.00 | **₹4,500** | n/a | ₹0 | ₹1,45,500.00 | MEDIUM |
| B SimplyCLICK | ₹1,50,000.00 | ₹0 | 7,500 (₹1,875.00) | ₹0 | ₹1,48,125.00 | MEDIUM |

| Ranking | #1 | #2 | #3 |
|---|---|---|---|
| Lowest payable now | A ₹1,45,000 | C ₹1,50,000 (wins the tie with B on worst-case effective cost: ₹1,45,500 vs ₹1,49,625) | B |
| Highest reward value | C ₹4,500 | B ₹1,875 | A ₹1,184.06 |
| Lowest effective cost | **A ₹1,43,815.94** | C ₹1,45,500 | B ₹1,48,125 |

Each ranking can have a different winner, which is why the product never collapses them into a single "savings" figure.

#### 13.8.7 Sensitivity: decision-critical questions

| Prime member? | O1 already used on Card A? | Effective-cost winner |
|---|---|---|
| No (expected) | No (expected) | **A** ₹1,43,815.94 |
| **Yes** | No | **C** ₹1,42,500.00 |
| No | **Yes** | **C** ₹1,45,500.00 (A becomes ₹1,48,775.11) |
| Yes | Yes | **C** ₹1,42,500.00 |

So two questions appear above the results: *"Are you an Amazon Prime member?"* and *"Have you already used the HDFC ₹5,000 iPhone offer on this card?"* Card B's cap-usage unknown doesn't change the winner, so it stays an assumption, not a question.

Valuation profile effects on Card A (Section 14):
- **Travel** profile: 0.50 − 0.023364 = ₹0.476636 → ₹1,727.81 → effective ₹1,43,272.19.
- **Conservative** profile: ₹0.15 statement credit (the lower of the two values the bank publishes) minus fee drag = ₹0.126636 → ₹459.06 → effective ₹1,44,540.94.

The winner doesn't change for a non-Prime user.

#### 13.8.8 EMI comparison: Card A, 6-month no-cost EMI (O2)

The rates are hypothetical: 15% p.a. reducing balance, ₹199 processing fee, 18% GST on interest and fees. "No points on EasyEMI" is from the official terms.

| Item | Calculation | Amount |
|---|---|---|
| Monthly rate | 15% / 12 | 1.25% |
| EMI factor (n = 6) | r(1+r)^n / ((1+r)^n − 1) | 0.17403381 |
| Principal charged (no-cost: 6 × EMI = price) | 1,50,000 / (6 × 0.17403381) | ₹1,43,650.25 |
| Upfront interest discount (merchant-funded) | 1,50,000 − 1,43,650.25 | ₹6,349.75 |
| Monthly EMI | | ₹25,000.00 |
| GST on interest (18% of each month's interest, summed over the schedule) | | ₹1,142.95 |
| Processing fee + GST | 199 + 35.82 | ₹234.82 |
| **Extra cost of EMI** | | **₹1,377.77** |
| Reward points | EasyEMI excluded | 0 |
| **Effective cost** | 1,50,000 + 1,377.77 | **₹1,51,377.77**, vs ₹1,43,815.94 for full payment with O1 |

The UI says: "No-cost EMI costs about ₹1,378 more than paying in full, plus you give up the ₹5,000 offer and the points." Time value of money is **not** discounted in the MVP (stated assumption). An optional discount-rate setting can come later.

---

### 13.9 Calculation trace and how the frontend shows it

Each option × mode writes trace steps. The whole option is stored as one `calculation_traces.trace` document.

```json
{
  "trace_schema_version": 1,
  "engine_version": "1.0.0+9f2c1ab",
  "input_hash": "6a1f...e2",
  "computed_for": {"purchase_date": "2026-12-02", "known_at": "2026-12-02T09:14:03Z"},
  "card": {"slug": "hdfc-regalia-gold-visa", "rule_version": {"id": "0190...", "version": 5,
           "valid_from": "2026-05-15", "valid_to": null, "content_hash": "c0de...",
           "last_verified_on": "2026-11-20", "confidence": "MEDIUM"}},
  "option": {"payment_mode": "FULL", "offer_ids": ["0190...o1"]},
  "modes": {
    "EXPECTED": {
      "steps": [
        {"seq": 1, "type": "OFFER", "offer_key": "amazon-hdfc-iphone-dec26", "result": "APPLIED",
         "conditions": [{"type": "ISSUER_IN", "value": "TRUE"}, {"type": "PAYMENT_MODE_IN", "value": "TRUE"},
                        {"type": "AMOUNT_AT_LEAST", "value": "TRUE", "detail": "150000.00 >= 50000.00 (pre-discount)"}],
         "usage": {"limit": 1, "used": null, "assumed": "UNUSED"},
         "amount": "5000.00", "source": {"citation_id": "...", "url": "https://...", "page": null}},
        {"seq": 2, "type": "CHARGED_AMOUNT", "formula": "price - instant_discounts", "value": "145000.00"},
        {"seq": 3, "type": "EXCLUSION_CHECK", "rule_key": "excl_fuel_wallet_rent_govt", "value": "FALSE",
         "detail": "no MCC candidate is in an excluded set"},
        {"seq": 4, "type": "EARN", "rule_key": "base_earn", "base": "145000.00", "basis": "200.00",
         "blocks": "725", "rate": "5", "rounding": "FLOOR_BLOCKS", "raw": "3625", "granted": "3625",
         "source": {"citation_id": "...", "quote": "<verbatim sentence from the issuer document>", "page": 1}},
        {"seq": 5, "type": "EARN_SKIPPED", "rule_key": "partner_bonus", "reason": "CONDITIONS_NOT_MET",
         "detail": "merchant amazon-in not in set partners_5x"},
        {"seq": 6, "type": "VALUATION", "profile": "PRACTICAL", "option_key": "products_vouchers",
         "inr_per_point": "0.35", "fee_drag_per_point": "0.023364", "net_inr_per_point": "0.326636",
         "points": "3625", "value": "1184.06", "notes": ["issuer states 'up to ₹0.35'"]},
        {"seq": 7, "type": "TOTALS", "amount_payable": "145000.00", "reward_value": "1184.06",
         "effective_cost": "143815.94"}
      ],
      "assumptions": [{"code": "OFFER_USAGE_ASSUMED_UNUSED", "fact": "offer_usage:o1", "answerable": true}]
    },
    "WORST": {"summary": {"amount_payable": "150000.00", "effective_cost": "148775.11"}, "steps": ["..."]},
    "BEST":  {"summary": {"amount_payable": "145000.00", "effective_cost": "143815.94"}, "steps": ["..."]}
  },
  "unmodelled_terms": [{"description": "SmartBuy accelerated earning caps not modelled", "impact": "UNKNOWN"}],
  "warnings": []
}
```

**API delivery:** `POST /optimizations` returns a *summary* per option: money fields, confidence, assumptions, and the top three explanation lines. The full trace is fetched lazily with `GET /optimizations/{id}/options/{option_id}/trace` when the user expands "How we calculated this".

The frontend renders the steps as a receipt:
- one row per step;
- a source badge that opens the official URL, page and quote;
- a freshness badge ("verified 12 days ago");
- assumption toggles that re-run the scenario with the answered fact.

**Template explanation** (MVP, deterministic, built from the trace):

> **Card A gives the lowest effective cost: ₹1,43,815.94.** You pay ₹1,45,000 after HDFC's ₹5,000 instant discount (assuming you haven't used this offer on this card yet). You earn 3,625 reward points (5 per ₹200 on ₹1,45,000), worth about ₹1,184 when redeemed for vouchers after the ₹99 + GST redemption fee. Amazon isn't one of this card's 5X partners. *Rules verified on 20 November 2026 from HDFC Bank's published terms.*

### 13.10 Edge cases (with numbers)

| # | Case | Inputs | Engine behaviour | Result |
|---|---|---|---|---|
| E1 | **Cap reached, with ambiguous wording** | Card B, ₹2,50,000 online (non-partner), no prior usage. The terms say 5X is "capped at 10,000 RP per calendar month" | Interpretation **I** (cap on the +4 bonus, INCREMENTAL): 2,500 + min(10,000, 10,000) = **12,500 RP**. Interpretation **II** (cap on total 5X points, TOTAL rule with overflow): ₹2,00,000 earns 10,000, then ₹50,000 at 1X = 500 → **10,500 RP** | 2,000 RP (₹500) difference. The analyst must choose and cite one. The other is recorded as an unmodelled ambiguity, and reconciliation tests both (hypothesis `ALT_CAP_INTERPRETATION`). Actual credits from users settle it over time |
| E2 | **Minimum just missed** | Card A, price ₹49,999. O1 requires ≥ ₹50,000 pre-discount | AMOUNT_AT_LEAST → FALSE, O1 not applied. Points floor(49,999 / 200) × 5 = 249 × 5 = **1,245 RP** | Payable ₹49,999. If O1's basis were AFTER_COUPONS, a ₹1,000 coupon on a ₹50,500 cart (net ₹49,500) would fail too. The trace states the basis used |
| E3 | **Excluded transaction plus fee** | Card A, ₹10,000 Amazon Pay balance top-up (txn type WALLET_LOAD). Wallet-load fee 1% + GST (hypothetical fee) | Exclusion TRUE (wallet loads earn no RP: official) → 0 RP. Fee ₹100 + ₹18 GST | Payable **₹10,118**, reward 0. Cards B and C also exclude wallet loads. The engine says "No card earns on this. Pick the card with no fee" |
| E4 | **Issuer changed the rules between recommendation and purchase** | Card A changed from 4 RP per ₹150 to 5 RP per ₹200 on 15 May 2026 (the earlier rate is inferred from the bank's own calculator text: [Assumption]). ₹15,000 purchase | Recommendation for 14 May: v4 → floor(15,000 / 150) × 4 = **400 RP**. Purchase recorded on 15 May: prediction uses v5 → floor(15,000 / 200) × 5 = **375 RP** | The transaction shows "Rules changed on 15 May 2026, between your recommendation and purchase: expected 375, not 400". Another real boundary: SimplyCLICK added Tata CLiQ as a 10X partner from 20 Mar 2026 (₹10,000 → 500 RP on 19 Mar, 1,000 RP on 20 Mar) |
| E5 | **Unverified stacking** | Card A: O1 (₹5,000 instant) and hypothetical O5 (5% posted cashback up to ₹2,000), no compatibility row | Default MUTUALLY_EXCLUSIVE → options {O1}, {O5}, {} | {O1} ranks first. Assumption: "HDFC hasn't confirmed these offers combine". If an analyst publishes a STACKABLE row, {O1, O5} appears and is ₹2,000 cheaper |
| E6 | **MCC actually matters** | A card with a bonus on an MCC set {electronics stores}. Offline store with two POSSIBLE MCCs, only one of them in the set | EXPECTED: no LIKELY evidence → UNKNOWN → bonus not applied. BEST: applied | A range is shown. Confidence **LOW**. Not a question (the user can't know). Text: "Depends on how the store's bank classifies the payment" |
| E7 | **Offer that cancels card rewards** | Offer: ₹500 instant, `NO_CARD_REWARDS`. The card would earn ₹900 in value without it | Options {offer}: reward 0, payable −₹500. {}: reward ₹900 | {} wins on effective cost by ₹400. {offer} wins on payable. Both shown in their rankings |
| E8 | **EMI clawback** | Card C, full payment now, but the user plans to convert to EMI later | Official terms: points clawed back if converted to EMI. Engine with `payment_mode=FULL` + user flag `may_convert_to_emi` → resolves the EMI exclusion as UNKNOWN | Expected (against the user): 0. Best: 3% or 5%. Message: "If you convert this to EMI later, ICICI reverses the reward" |
| E9 | **Split payment** | Order ₹60,000: ₹20,000 from gift-card balance, ₹40,000 on card | The user enters the charged amount. Offer minimum checked against its declared basis | Earn on ₹40,000 only. An offer requiring "₹50,000 on card" fails, with an explanation |

### 13.11 Performance and limits

- Rule sets are cached in-process by version id (they are immutable). A comparison of 5 cards × 2 modes × ≤ 4 offer sets × 3 modes is ~120 pure evaluations, typically well under 50 ms in Python.
- Hard limits: 10 cards per comparison, 10 candidate offers per card (greedy fallback beyond), 6 unknowns in the sensitivity check.
- The engine is synchronous and stateless. If it ever becomes a bottleneck, it is the first candidate for extraction into its own service (Section 6.4).
