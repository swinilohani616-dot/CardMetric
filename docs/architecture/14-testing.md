# Part 14: Testing Strategy

Covers section 20.

---

## 20. Testing Strategy

### 20.1 Shape of the test suite

The calculation engines are pure functions, so **most of the confidence comes from fast, exhaustive engine tests**. Slower layers test wiring, persistence, security and the user journey.

| Layer | Tools | What it proves | Runs |
|---|---|---|---|
| Unit (engines) | pytest | Each rule type, condition evaluator, rounding mode, cap, fee, EMI, valuation profile and hypothesis | Every push, < 30 s |
| Property-based | Hypothesis | Invariants hold for all generated inputs (20.6) | Every push |
| **Golden scenarios** | pytest + YAML fixtures | Engine outputs equal hand-verified expected outputs for real card versions (20.7) | Every push. Also before each publish (admin) |
| Unit (services) | pytest + fakes | Orchestration, authorisation, state transitions | Every push |
| Integration (DB) | pytest + real PostgreSQL (CI service container) | Migrations, constraints, triggers, repositories, bitemporal queries | Every push |
| API | FastAPI TestClient, **Schemathesis** (OpenAPI-driven fuzzing) | Contracts, validation, error formats, idempotency | Every push |
| Security | IDOR matrix, role matrix, upload samples, OWASP ZAP baseline (staging), `pip-audit`, `npm audit`, gitleaks | Isolation and hardening | Push + nightly |
| End-to-end | Playwright (+ axe for accessibility) | Main journeys in a browser | On PRs to main, nightly |
| AI evaluation | Eval runner (Batches API) | Extraction precision/recall, false-confidence rate (Section 16.6) | On prompt/model/schema change |
| Performance | Locust or k6 | Optimizer p95 < 300 ms at target load | Weekly + before launch |
| Reproducibility | Nightly job | Re-running stored inputs reproduces stored `trace_hash` | Nightly (sampled) |

Coverage targets: **engines ≥ 95% branch coverage**, services ≥ 85%, overall ≥ 80%. Coverage is a floor, not the goal. The golden and property tests are the goal.

### 20.2 Financial calculation scenarios (expected outcomes)

Rule sets as in Section 13.8.1 (official terms retrieved 1 Dec 2026, simplified). Offers O1/O5, EMI rate and fees, and wallet-load fee are hypothetical. Every expected value below was computed with `Decimal` arithmetic.

| ID | Scenario | Expected outcome |
|---|---|---|
| F1 | Regalia Gold, ₹199 | 0 RP (below the ₹200 minimum and less than one ₹200 block) |
| F2 | Regalia Gold, ₹200 | 5 RP |
| F3 | Regalia Gold, ₹1,45,000 | 725 blocks → 3,625 RP |
| F4 | Regalia Gold, ₹1,50,000 | 3,750 RP |
| F5 | Regalia Gold, ₹3,200 at Myntra, no prior partner usage | 80 base + 320 bonus = **400 RP** |
| F6 | Same, confirmed prior bonus usage 4,830 this month | 80 + min(320, 170) = **250 RP** |
| F7 | SimplyCLICK, ₹1,50,000 at Amazon (online, not a 10X partner), no usage | 1,500 + 6,000 = **7,500 RP**, ₹1,875.00 at ₹0.25 |
| F8 | SimplyCLICK, ₹2,50,000 online non-partner | Interpretation I (cap on +4 bonus) **12,500 RP**. Interpretation II (cap on all 5X points) **10,500 RP**. The test asserts the *configured* interpretation and that the hypothesis engine produces the other |
| F9 | SimplyCLICK, ₹10,000 at Tata CLiQ on 19 Mar 2026 vs 20 Mar 2026 | 500 RP (5X online) vs **1,000 RP** (10X partner from 20 Mar) |
| F10 | SimplyCLICK, ₹3,000 fuel | 0 RP (excluded) |
| F11 | Amazon Pay ICICI, ₹1,50,000 at Amazon | Prime = true: ₹7,500. Prime = false: ₹4,500. Prime unknown: expected ₹4,500, best ₹7,500, worst ₹4,500 |
| F12 | Amazon Pay ICICI, ₹1,50,000 on EMI | ₹0 (all EMI excluded) |
| F13 | O1 with price ₹49,999 vs ₹50,000 | Not applied (Regalia 1,245 RP) vs applied: charged ₹45,000 → **1,125 RP** |
| F14 | O1 + O5 with no compatibility row | Two separate options. Best effective cost uses O1. Assumption `STACKING_NOT_CONFIRMED` present |
| F15 | Offer ₹500 instant with `NO_CARD_REWARDS` vs card earning ₹900 value | Empty-set option wins on effective cost by ₹400. Offer option wins "pay least now" |
| F16 | No-cost EMI, 6 months, 15% p.a., ₹199 fee, price ₹1,50,000 | Principal ₹1,43,650.25. EMI ₹25,000.00. GST on interest ₹1,142.95. Processing + GST ₹234.82. **Extra ₹1,377.77** |
| F17 | Regalia Gold, ₹10,000 wallet load, hypothetical 1% fee | 0 RP. Fee ₹100 + ₹18 GST. Payable **₹10,118.00** |
| F18 | Regalia Gold, ₹15,000 on 14 May 2026 (v4: 4 per ₹150) vs 15 May 2026 (v5: 5 per ₹200) | **400 RP** vs **375 RP** |
| F19 | Full iPhone scenario (Section 13.8) | Effective cost: A ₹1,43,815.94, C ₹1,45,500.00, B ₹1,48,125.00. Rankings R1 [A, C, B], R2 [C, B, A], R3 [A, C, B]. Decision-critical facts = {Prime, O1 usage}. Not B's cap |
| F20 | F19 with Prime = true | R3 winner C at ₹1,42,500.00 |
| F21 | IST boundary: transaction 15 May 2026 00:10 IST (= 14 May 18:40 UTC) | Uses v5 (IST date), not v4 |

### 20.3 Cap, exclusion and offer-compatibility tests

- **Caps:** headroom from recorded usage; shared caps across rules; per-transaction caps applied before period caps; SPEND-unit caps limit the base, not the reward; cap overflow to the next rule in an exclusive group (TOTAL semantics); statement-cycle vs calendar-month periods with a known/unknown `statement_day`; WORST mode sets headroom to 0 when usage is unconfirmed; back-dated insert re-allocates later transactions (F5 → F6 path).
- **Exclusions:** MCC candidate sets agree (definite FALSE) or disagree (UNKNOWN → resolved by mode); TXN_TYPE exclusions; `excludes_rule_keys` scope (one rule vs all); rail exclusions (`UPI`) only when sourced.
- **Offers:** minimum basis (pre-discount vs after coupons); `max_benefit` cap; usage limits (unknown/used/unused); default mutual exclusion; explicit STACKABLE; maximal-set enumeration including the empty set; dominance pruning keeps traces; `card_rewards_policy` variants; expired offers excluded at the `valid_during` boundary (IST); user-asserted offers visible only to their owner.

### 20.4 Valuation scenarios

| ID | Scenario | Expected |
|---|---|---|
| V1 | 3,625 Regalia RP, PRACTICAL | ₹0.326636/RP → **₹1,184.06**, warning `UPPER_BOUND_VALUE` |
| V2 | Same, CONSERVATIVE, statement credit listed at both ₹0.20 and ₹0.15 | Uses 0.15 → ₹0.126636 → **₹459.06**, warning `CONFLICTING_SOURCE_VALUES` |
| V3 | Same, TRAVEL | ₹0.476636 → **₹1,727.81** |
| V4 | Gold Catalogue (₹0.65) marked LIMITED | Not chosen by PRACTICAL. Reported as upper bound **₹2,271.56** |
| V5 | 80,000 RP, TRAVEL, portal cap 50,000/month | 50,000 × 0.476636 + 30,000 × 0.326636 = **₹33,630.88** (not ₹40,000) |
| V6 | Transfer 2:1 at an estimate of ₹0.60/mile vs 1:1 at ₹0.30 with a ₹199 + GST fee | Net 0.300000 vs 0.253036 → the 2:1 partner is chosen |
| V7 | Amazon Pay balance ₹4,500 | Value ₹4,500.00, warning `RESTRICTED_USE` |
| V8 | CUSTOM ₹2.00/RP for Regalia | Clamped to the maximum documented ₹0.65, warning `CUSTOM_VALUE_CLAMPED` |
| V9 | All options SUSPENDED | Value 0, `NO_REDEMPTION_OPTION`, confidence LOW |

### 20.5 Reconciliation scenarios

| ID | Setup | Expected status / cause |
|---|---|---|
| R1 | Expected 400, actual 400 | `MATCHED` |
| R2 | Expected 400, actual 399 (tolerance 2) | `MATCHED` |
| R3 | Expected 400, actual 250, cap premise askable | `INSUFFICIENT_INFORMATION`, `CAP_REACHED_POSSIBLE`, question q_cap_prior_spend |
| R3a | R3 + answer YES | `EXPLAINED_DIFFERENCE`, `CAP_REACHED`, CONFIRMED |
| R3b | R3 + answer NO, facts complete, window elapsed | `NEEDS_INVESTIGATION`, `UNEXPLAINED_SHORTFALL`, bank query template present |
| R4 | Actual 80 before the posting window closes | `AWAITING_REWARDS`, `BONUS_PENDING` |
| R4a | Actual 80 after the window closes, no MCC reported | `EXPLAINED_DIFFERENCE`, `BASE_ONLY`, PROBABLE |
| R5 | Full refund | `INVALIDATED_BY_REFUND`. If actual > 0, note `POINTS_MAY_BE_REVERSED` |
| R6 | Regalia ₹15,000 (375 RP), partial refund ₹4,500, rule `RECOMPUTE_NET` → expected 260. Actual 263 | `EXPLAINED_DIFFERENCE`, `REFUND_METHOD` (PRO_RATA reproduces 263) + analyst signal |
| R7 | No actual, `today > expected_post_by` | `AWAITING_REWARDS`, overdue = true |
| R8 | Expected 400 (best 400), actual 600 | `NEEDS_INVESTIGATION`, severity INFO, `UNMODELLED_PROMOTION` |
| R9 | Statement total equals the sum of 4 predictions (1,240) | Group `MATCHED`, each transaction `MATCHED` / `AGGREGATE_MATCH` |
| R9a | Statement total 1,000 with "not all purchases recorded" | Group `INSUFFICIENT_INFORMATION` |
| R10 | Rule correction published after the prediction | Original prediction unchanged. `REVISED_RULE_CORRECTION` added. Report shows both |
| R11 | Negative actual (clawback) after `MATCHED` on Amazon Pay ICICI | `INSUFFICIENT_INFORMATION` with question `EMI_CONVERSION` |

### 20.6 Property-based invariants (Hypothesis)

| # | Invariant |
|---|---|
| P1 | **Determinism:** `evaluate(x) == evaluate(x)` and the `trace_hash` values are equal. Shuffling input collections doesn't change the output |
| P2 | Non-negativity: points, cashback, discounts and fees ≥ 0. Payable ≥ 0 |
| P3 | For a fixed option without offers: earned points are non-decreasing in amount |
| P4 | Granted rewards never exceed cap headroom. Headroom never goes negative |
| P5 | Ordering of modes: benefit(WORST) ≤ benefit(EXPECTED) ≤ benefit(BEST). Effective cost is ordered the opposite way |
| P6 | `FLOOR_BLOCKS` ≤ `PRO_RATA_HALF_UP` for the same inputs |
| P7 | Valuation ≤ points × maximum documented gross ₹/point (excluding labelled estimates) |
| P8 | Ranking is a total order. The winner is invariant to input order. No option is hidden |
| P9 | Engine outputs contain only `Decimal`/`int`/`str`, never `float` |
| P10 | Reconciliation: if actual = expected, the status is MATCHED for every combination of facts |

### 20.7 Building the reference dataset of verified rules and expected results

1. **Per card version:** at least 8 golden scenarios covering base earn, each accelerated rule, each cap (below/at/above), each exclusion family, the minimum threshold, rounding edges (₹199/₹200), a refund, and a version boundary.
2. **Two-person rule:** analyst A writes inputs and expected outputs **by hand from the source document** (spreadsheet allowed, our engine not allowed). Analyst B independently recomputes. Disagreements are resolved against the source and documented.
3. **Stored as YAML** next to the version's content hash:

   ```yaml
   id: regalia-gold-v5-partner-cap-partial
   card: hdfc-regalia-gold-visa
   rule_version: {version: 5, content_hash: c0de...}
   sources: [{citation_id: 0193e..., verified_on: 2026-11-20}]
   input:
     purchase_date: 2026-12-10
     merchant: myntra
     amount: "3200.00"
     payment_mode: FULL
     cap_usage: {partner_5x_cap: {used: "4830", confirmed: true}}
   expected:
     EXPECTED: {points: "250", cashback: "0.00", amount_payable: "3200.00"}
   authored_by: analyst_a
   verified_by: analyst_b
   ```

4. **Real-world confirmation:** reconciliations that end `MATCHED` with HIGH confidence, from users with `AGGREGATE_MCC_LEARNING` consent, can be promoted (de-identified: amount band, merchant, card, date) to "observed" golden scenarios. They are the strongest evidence that our interpretation matches the bank's.
5. **Historical tests never retire.** When v6 is published, v5's scenarios stay and keep passing. They are what guarantees December purchases are still verified with December's rules.
6. **Publish gate:** the admin publish endpoint runs the card's golden suite against the draft. Any change in an expected value requires an explicit reviewer acknowledgement, recorded in the audit log.

### 20.8 Historical rule-version tests

- **H1** IST date boundary (F21), and `valid_to` exclusivity.
- **H2** The exclusion constraint rejects overlapping PUBLISHED versions. SUPERSEDED versions may overlap.
- **H3** An `UPDATE` on a published version's content raises an error. Inserting/updating/deleting child rows of a non-DRAFT version raises an error. `valid_to` can be set only once.
- **H4** The "as known at" query returns the superseded version for earlier knowledge times and the correction afterwards.
- **H5** Publishing a new version never alters existing `reward_predictions` or `calculation_traces` (row counts and hashes are unchanged).
- **H6** Re-running a stored prediction's inputs reproduces its `trace_hash` (fixtures in CI, and a nightly production sample).

### 20.9 Security tests

- **IDOR matrix:** for every route with a path id, create the resource as user A and call it as user B → 404. Generated from the OpenAPI route list, so new endpoints are covered automatically. A route that is missing from the matrix fails CI.
- **Role matrix:** every admin route × every role → expected 2xx/403. Maker-checker tests (the author can't approve their own version).
- **Input:** Luhn card-number detection (positive and negative samples), oversized payloads, decimal edge cases (`1e309`, `NaN`, negative amounts, excessive precision), Unicode confusables in merchant search.
- **Uploads:** polyglot files, PDFs with JavaScript, encrypted PDFs, decompression bombs, EXIF/GPS stripping verified.
- **Auth:** expired, wrong-audience and `alg=none` tokens. A user token on admin routes. Admin without MFA.
- **Rate limits:** 429 with `Retry-After`.
- **Headers:** CSP, HSTS and CORS asserted by tests.
- **Dynamic scan:** OWASP ZAP baseline against staging, nightly.
- **Supply chain:** `pip-audit`, `npm audit` (high severity fails the build), gitleaks, Renovate PRs.

### 20.10 End-to-end journeys (Playwright)

1. Register (consents) → add 3 cards → optimize the iPhone scenario → answer the Prime question → see the winner change → "I bought this".
2. Record actual rewards 250 → answer "Yes" → EXPLAINED. Second run answer "No" → NEEDS_INVESTIGATION with template.
3. Statement-level entry → group MATCHED.
4. Settings: withdraw REWARD_REMINDERS → no reminder job enqueued. Export data. Delete account → sign-in fails afterwards.
5. Admin: upload a source → create a citation → draft version → approval blocked for the author → second admin approves → impact report → publish → the optimizer uses the new version on the new date and the old version on old dates.
