# Part 6: REST API Specification

Covers section 12. Base path `/api/v1`. JSON only. **Money and reward quantities are decimal strings.** Dates are ISO `YYYY-MM-DD` (IST calendar dates). Instants are ISO 8601 UTC. Lists use cursor pagination: `?limit=` (default 20, max 100) and `&cursor=`, returning `{ "items": [...], "next_cursor": "..." | null }`. Errors use RFC 9457 `application/problem+json` (Section 11.7).

---

## 12. REST API Specification

### 12.1 Authentication model

| Audience | How | Header |
|---|---|---|
| Public | None (rate-limited per IP). Anonymous optimizer calls carry an `X-Anon-Session` random token (hashed server-side) | n/a |
| User | IdP-issued JWT, user audience | `Authorization: Bearer <jwt>` |
| Admin | IdP-issued JWT, admin audience, MFA (`amr`) required + role | `Authorization: Bearer <jwt>` |

Sign-up, sign-in, OTP and Google sign-in are handled by the identity provider's SDK. The backend's only auth endpoint is first-time **registration** (consent capture), which creates the `users` row.

### 12.2 Common error responses

| Status | Code examples | When |
|---|---|---|
| 400 | `MALFORMED_REQUEST` | Unparseable JSON |
| 401 | `UNAUTHENTICATED` | Missing, expired or invalid token |
| 403 | `FORBIDDEN`, `MFA_REQUIRED`, `MAKER_CHECKER_VIOLATION`, `CONSENT_REQUIRED` | Role or consent missing |
| 404 | `NOT_FOUND` | Missing **or not owned** by the caller |
| 409 | `CONFLICT`, `IDEMPOTENCY_KEY_REUSED`, `OVERLAPPING_VALIDITY`, `ILLEGAL_STATE_TRANSITION` | State conflicts |
| 413 / 415 | `PAYLOAD_TOO_LARGE`, `UNSUPPORTED_MEDIA_TYPE` | Uploads |
| 422 | `VALIDATION_FAILED` (with `errors[]` per field), `SENSITIVE_DATA_DETECTED`, `RULES_UNAVAILABLE_FOR_DATE` | Semantic validation |
| 429 | `RATE_LIMITED` (+ `Retry-After`) | Limits |
| 500 / 503 | `INTERNAL`, `UNAVAILABLE` | Server errors (`request_id` only) |

### 12.3 Public endpoints

| Method | URL | Purpose | Validation / notes |
|---|---|---|---|
| GET | `/health` | Liveness/readiness | n/a |
| GET | `/catalog/issuers` | List supported issuers | n/a |
| GET | `/catalog/cards?q=&issuer=&network=` | Search card variants | `q` ≤ 80 chars, trigram search |
| GET | `/catalog/cards/{slug}` | Card detail: current rules summary, unmodelled terms, sources, last verified, confidence | 404 if unknown |
| GET | `/catalog/cards/{slug}/rule-versions` | Version history (validity, change summary) | n/a |
| GET | `/catalog/cards/{slug}/redemption-options` | Redemption options for the current version | n/a |
| GET | `/merchants?q=` | Merchant search (aliases) | n/a |
| GET | `/merchants/{slug}/offers?date=` | Published, verified offers valid on a date | `date` within ±90 days |
| POST | `/optimizations` | **Anonymous** comparison (catalogue card slugs instead of user cards) | Max 5 cards. 20/hour/IP. Not saved beyond 24 hours |

### 12.4 Authenticated user endpoints

| Area | Method | URL | Purpose |
|---|---|---|---|
| Registration | POST | `/me/registration` | Create the user after IdP sign-in. Records the notice version and consents |
| Profile | GET / PATCH | `/me` | Read or update display name and timezone |
| Deletion | POST | `/me/deletion-requests` | Request account deletion (Section 18.11) |
| Export | POST / GET | `/me/exports`, `/me/exports/{id}` | Asynchronous JSON export, downloaded via a short-lived signed URL |
| Consents | GET / PUT | `/me/consents` | Read state, grant or withdraw per purpose |
| Facts | GET / PUT | `/me/facts` | e.g. `AMAZON_PRIME_MEMBER` |
| Valuation | GET / PUT | `/me/valuation-preferences` | Profile per program |
| Spend profile | GET / PUT | `/me/spend-profile` | Declared monthly spend per category |
| Grievance | POST | `/me/grievances` | DPDP grievance |
| User cards | GET / POST | `/me/cards` | List or add a held card |
| | PATCH / DELETE | `/me/cards/{id}` | Update nickname/statement day. DELETE sets status REMOVED |
| Asserted offers | GET / POST / DELETE | `/me/asserted-offers[/{id}]` | Offers the user saw at checkout (private, auto-expiring) |
| Optimizations | POST | `/optimizations` | Compare the user's cards for a purchase (saved) |
| | GET | `/optimizations` | History |
| | GET | `/optimizations/{id}` | Results and rankings |
| | GET | `/optimizations/{id}/options/{option_id}/trace` | Full calculation trace |
| | POST | `/optimizations/{id}/answers` | Answer decision-critical questions. Returns a new linked scenario |
| Transactions | POST | `/transactions` | Record a purchase (`Idempotency-Key` required) |
| | GET | `/transactions?card=&from=&to=&status=` | List with reconciliation status |
| | GET / PATCH / DELETE | `/transactions/{id}` | Detail. Correct facts (creates a new prediction). Hard delete |
| | POST | `/transactions/{id}/adjustments` | Refund or reversal |
| | GET | `/transactions/{id}/predictions` | Expected rewards, all versions |
| | POST / GET | `/transactions/{id}/actual-rewards` | Record or list credited rewards (`Idempotency-Key`) |
| | DELETE | `/actual-rewards/{id}` | Remove a mistaken entry |
| | GET | `/transactions/{id}/reconciliation` | Current status + history |
| Reconciliation | POST | `/reconciliations/{id}/answers` | Answer pending questions. Triggers a re-run |
| Statements | POST / GET | `/statement-rewards` | Statement-level reward totals |
| | GET | `/statement-rewards/{id}/reconciliation` | Group reconciliation |
| Verification | GET | `/verification/queue` | Awaiting, overdue, needs-input items |
| Portfolio | GET | `/portfolio/insights?months=6` | Latest snapshot (computes on demand if stale) |
| Advisor | GET | `/advisor/recommendations` | Inbox |
| | POST | `/advisor/recommendations/{id}/feedback` | `SEEN` / `SAVED` / `DISMISSED` / `ACTED` + reason |
| Feedback | POST | `/feedback` | Card request, card-info issue or advisor data issue (also available to anonymous users for card requests, rate-limited) |

### 12.5 Administrator endpoints (`/api/v1/admin/...`)

| Area | Method | URL | Role | Purpose |
|---|---|---|---|---|
| Sources | GET / POST / PATCH | `/admin/source-watches[/{id}]` | EDITOR | Register official URLs, fetch policy, terms review notes |
| | POST | `/admin/source-documents` (multipart) | EDITOR | Upload a document (Section 18.8 checks) |
| | GET | `/admin/source-documents/{id}` and `/diff?against={id}` | EDITOR | View and text diff |
| | POST | `/admin/source-documents/{id}/citations` | EDITOR | Create a citation. Response includes `quote_verified` |
| Extraction | POST | `/admin/source-documents/{id}/extractions` | EDITOR | Start an AI extraction job |
| | GET | `/admin/extractions/{id}` | EDITOR | Candidates with triage |
| | PATCH | `/admin/extraction-candidates/{id}` | EDITOR | Accept / edit / reject |
| Catalogue | POST / PATCH | `/admin/issuers`, `/admin/reward-programs`, `/admin/card-products` | EDITOR | Manage the catalogue |
| Rule versions | POST | `/admin/card-products/{id}/rule-versions` | EDITOR | New DRAFT (optional `clone_from`) |
| | GET | `/admin/rule-versions/{id}` | EDITOR | Full content |
| | PUT | `/admin/rule-versions/{id}/content` | EDITOR | Replace the DRAFT content (validated DSL) |
| | POST | `/admin/rule-versions/{id}/submit` | EDITOR | DRAFT → IN_REVIEW |
| | POST | `/admin/rule-versions/{id}/approve` / `reject` | REVIEWER (≠ creator) | Maker-checker |
| | GET | `/admin/rule-versions/{id}/impact` | REVIEWER | Golden-scenario deltas, affected users, open predictions |
| | POST | `/admin/rule-versions/{id}/publish` | PUBLISHER (+ step-up) | Set validity and publish |
| | POST | `/admin/rule-versions/{id}/supersede` | EDITOR | Start a correction draft for the same validity |
| | POST | `/admin/rule-versions/{id}/verifications` | REVIEWER | Record a re-verification (no content change) |
| | GET | `/admin/rule-versions/{a}/diff/{b}` | EDITOR | Field-level diff by `rule_key` |
| Merchants | CRUD | `/admin/merchants`, `/aliases`, `/channels`, `/mcc-evidence` | EDITOR | Merchant data |
| Offers | POST / PUT / POST | `/admin/offers`, `/admin/offers/{id}/submit\|approve\|publish\|withdraw` | EDITOR / REVIEWER / PUBLISHER | Offer lifecycle |
| | POST | `/admin/offer-compatibility` | REVIEWER | Stackability rows (citation required) |
| Golden tests | GET / POST | `/admin/golden-scenarios` and `/admin/golden-runs` | REVIEWER | Reference scenarios and runs against drafts |
| Audit | GET | `/admin/audit-logs?entity_type=&entity_id=` | REVIEWER | Audit viewer |
| Admin users | GET / POST / PATCH | `/admin/users` | SUPERADMIN | Roles |
| Support | POST | `/admin/support-sessions` | SUPPORT | Break-glass session (needs the user's consent code + ticket) |

### 12.6 Examples

#### `POST /api/v1/me/registration`

```json
// request
{ "notice_version": "2026-12-01",
  "age_confirmed_18_plus": true,
  "consents": { "CORE_SERVICE": true, "REWARD_REMINDERS": true, "AI_NARRATION": false,
                "AGGREGATE_MCC_LEARNING": false } }
// 201
{ "id": "0193a1f0-6b1c-7c2e-9a51-3f1d2e4b5c6d", "email": "u***@example.com",
  "consents": { "CORE_SERVICE": "GRANTED", "REWARD_REMINDERS": "GRANTED", "AI_NARRATION": "WITHDRAWN",
                "AGGREGATE_MCC_LEARNING": "WITHDRAWN" } }
```
Validation: `CORE_SERVICE` must be true. `age_confirmed_18_plus` must be true. Errors: 409 if already registered. 422 if a required consent is missing.

#### `POST /api/v1/me/cards`

```json
// request
{ "card_product_slug": "hdfc-regalia-gold-visa", "nickname": "Regalia", "statement_day": 15 }
// 201
{ "id": "0193a1f2-...", "card": { "slug": "hdfc-regalia-gold-visa", "name": "Regalia Gold", "issuer": "HDFC Bank",
  "network": "VISA", "rules_last_verified_on": "2026-11-20", "confidence": "MEDIUM" },
  "nickname": "Regalia", "statement_day": 15, "status": "ACTIVE" }
```
Errors: 404 for an unknown slug. 409 for a duplicate nickname. 422 if `statement_day` is outside 1–31.

#### `POST /api/v1/optimizations`

```json
// request
{
  "merchant": { "slug": "amazon-in", "channel": "AMAZON_IN_WEB_APP" },
  "product_name": "iPhone 18 Pro Max",
  "product_category": "SMARTPHONES",
  "amount": "150000.00",
  "purchase_date": "2026-12-02",
  "payment_modes": [ { "mode": "FULL" }, { "mode": "NO_COST_EMI", "tenure_months": 6 } ],
  "user_card_ids": ["0193a1f2-...regalia", "0193a1f3-...simplyclick", "0193a1f4-...amazonpay"],
  "user_facts": {},
  "cap_usage_overrides": {},
  "asserted_offer_ids": [],
  "valuation_profile": "PRACTICAL",
  "shopping_url": "https://www.amazon.in/dp/XXXXXXXX?tag=abc"
}
```
Validation: `amount` 1–1,00,00,000. `purchase_date` within −365/+90 days. 1–10 cards, all owned by the caller. Only the URL's domain is kept, and it must match the merchant if both are given.

```json
// 201 (abridged)
{
  "id": "0193a200-...",
  "computed_at": "2026-12-02T09:14:03Z", "engine_version": "1.0.0+9f2c1ab",
  "decision_critical_questions": [
    { "fact": "AMAZON_PRIME_MEMBER", "question": "Are you an Amazon Prime member?",
      "if_yes_winner": "Amazon Pay ICICI", "answers": [true, false] },
    { "fact": "offer_usage:0193...o1", "question": "Have you already used the HDFC ₹5,000 iPhone offer on this card?",
      "if_yes_winner": "Amazon Pay ICICI", "answers": [true, false] }
  ],
  "rankings": {
    "lowest_payable":        [ "opt_A_full_O1", "opt_C_full", "opt_B_full" ],
    "highest_reward_value":  [ "opt_C_full", "opt_B_full", "opt_A_full_O1" ],
    "lowest_effective_cost": [ "opt_A_full_O1", "opt_C_full", "opt_B_full" ]
  },
  "options": [
    {
      "id": "opt_A_full_O1", "card": { "nickname": "Regalia", "slug": "hdfc-regalia-gold-visa" },
      "payment_mode": "FULL", "eligibility": "ELIGIBLE", "confidence": "MEDIUM",
      "offers_applied": [ { "title": "₹5,000 instant discount (HDFC credit cards)", "provenance": "VERIFIED" } ],
      "expected": { "price": "150000.00", "instant_discount": "5000.00", "fees": "0.00",
                    "amount_payable": "145000.00", "cashback": "0.00",
                    "points": "3625", "points_value": "1184.06", "points_inr_per_point": "0.326636",
                    "reward_value": "1184.06", "effective_cost": "143815.94" },
      "worst":  { "amount_payable": "150000.00", "reward_value": "1224.89", "effective_cost": "148775.11" },
      "best":   { "amount_payable": "145000.00", "reward_value": "1184.06", "effective_cost": "143815.94" },
      "assumptions": [ { "code": "OFFER_USAGE_ASSUMED_UNUSED", "text": "Assumes you haven't used this offer on this card." } ],
      "explanation": [ "₹5,000 HDFC instant discount applied.", "5 points per ₹200 on ₹1,45,000 = 3,625 points.",
                       "Amazon isn't a 5X partner for this card." ],
      "rules": { "version": 5, "valid_from": "2026-05-15", "last_verified_on": "2026-11-20",
                 "source_url": "https://www.hdfc.bank.in/..." },
      "warnings": [ "UPPER_BOUND_VALUE" ]
    },
    {
      "id": "opt_A_emi6_O2", "payment_mode": "NO_COST_EMI", "emi_tenure_months": 6,
      "expected": { "amount_payable": "143650.25", "emi_monthly": "25000.00", "emi_extra_cost": "1377.77",
                    "points": "0", "reward_value": "0.00", "effective_cost": "151377.77" },
      "explanation": [ "No reward points on EasyEMI.", "GST on interest ₹1,142.95 + processing fee ₹234.82." ]
    }
  ],
  "not_ranked": [],
  "disclaimer": "Estimates based on published card terms and the facts you provided. Final rewards are determined by your bank."
}
```

#### `POST /api/v1/transactions` (header `Idempotency-Key: 6f0c…`)

```json
// request
{ "user_card_id": "0193a1f2-...regalia", "purchase_result_id": "opt_A_full_O1",
  "merchant_slug": "myntra", "transaction_date": "2026-12-10",
  "amount_charged": "3200.00", "original_price": "3200.00", "instant_discount_received": "0.00",
  "payment_mode": "FULL", "note": "Winter jacket" }
// 201
{ "id": "0193b000-...", "status": "ACTIVE",
  "prediction": { "kind": "AT_TRANSACTION", "rule_version": { "version": 5, "valid_from": "2026-05-15" },
                  "points": { "expected": "400", "worst": "80", "best": "400" },
                  "components": [ { "rule_key": "base_earn", "points": "80", "post_by": "2027-01-15" },
                                  { "rule_key": "partner_bonus", "points": "320", "post_by": "2027-01-15" } ],
                  "assumptions": [ { "code": "CAP_USAGE_FROM_RECORDED_ONLY" } ] },
  "reconciliation": { "status": "AWAITING_REWARDS", "overdue": false } }
```
Validation: the card is owned by the caller. `amount_charged` > 0. The note goes through the Luhn check and is ≤ 500 characters. The date isn't in the future. Errors: 409 when the same idempotency key is reused with a different body.

#### `POST /api/v1/transactions/{id}/actual-rewards` (header `Idempotency-Key`)

```json
// request
{ "reward_unit": "POINTS", "quantity": "250", "credited_on": "2027-01-16", "component_hint": "UNKNOWN",
  "no_refunds_confirmed": true }
// 201: returns the new reconciliation
{ "actual_reward_id": "0193c...", "reconciliation": {
    "id": "0193c1...", "status": "INSUFFICIENT_INFORMATION", "cause_codes": ["CAP_REACHED_POSSIBLE"],
    "expected": "400", "actual": "250", "difference": "-150",
    "headline": "You received 250 points; we expected 400.",
    "pending_questions": [ { "id": "q_cap_prior_spend",
      "text": "Did you spend about ₹48,400 or more at Myntra, Nykaa, Reliance Digital or Marks & Spencer with this card earlier in December?",
      "answers": ["YES", "NO", "NOT_SURE"] } ] } }
```

#### `POST /api/v1/reconciliations/{id}/answers`

```json
// request
{ "answers": { "q_cap_prior_spend": "NO" } }
// 200
{ "status": "NEEDS_INVESTIGATION", "cause_codes": ["UNEXPLAINED_SHORTFALL"],
  "headline": "Our model of the published terms doesn't explain the 150-point difference.",
  "bank_query_template": "On 10 Dec 2026 I paid ₹3,200 at Myntra with my HDFC Regalia Gold credit card. Under the card's published terms (5X at Myntra) I expected 400 reward points, but 250 were credited. Could you explain how the points were calculated?" }
```

#### `GET /api/v1/portfolio/insights?months=6`

```json
{ "period": { "from": "2026-06-01", "to": "2026-11-30" }, "data_sufficiency": "MEDIUM",
  "basis": { "recorded_transactions": 41, "declared_profile_used": true },
  "categories": [
    { "category": "ONLINE_SHOPPING", "monthly_spend": "18500.00", "best_card_held": "Amazon Pay ICICI",
      "effective_return_pct": "3.00", "best_in_catalogue_pct": "5.00", "gap_inr_per_year": "4440.00",
      "note": "Gap closes if you are a Prime member (5%)." },
    { "category": "TRAVEL_FLIGHTS", "monthly_spend": "9000.00", "best_card_held": "Regalia Gold",
      "effective_return_pct": "0.82", "best_in_catalogue_pct": "...", "gap_inr_per_year": "..." }
  ],
  "overlaps": [ { "cards": ["SimplyCLICK", "Amazon Pay ICICI"], "category": "ONLINE_SHOPPING",
                  "message": "Both cover online shopping; Amazon Pay ICICI is better for Amazon, SimplyCLICK for its 10X partners." } ],
  "card_usage": [ { "card": "Regalia Gold", "share_of_spend_pct": "46.2" } ] }
```

#### `GET /api/v1/advisor/recommendations`

```json
{ "items": [
  { "id": "0193d...", "type": "NO_CHANGE", "created_at": "2026-12-01T03:00:00Z", "confidence": "MEDIUM",
    "summary": "Your three cards already cover your recorded spending well. The best new card we found would add about ₹620 a year after fees, which is below our ₹1,500 threshold.",
    "breakdown": { "best_candidate": "…", "incremental_rewards": "2120.00", "rewards_lost": "910.00",
                   "annual_fee_net": "590.00", "net_benefit": "620.00" } } ],
  "next_cursor": null }
```

#### `PUT /api/v1/admin/rule-versions/{id}/content` (EDITOR)

```json
{ "rules_schema_version": 1,
  "earn_rules": [
    { "rule_key": "base_earn", "reward_unit": "POINTS", "rate": "5", "rate_basis_amount": "200.00",
      "rate_semantics": "TOTAL", "rounding_method": "FLOOR_BLOCKS", "reward_base": "CHARGED_AMOUNT",
      "min_txn_amount": "200.00", "priority": 0, "posting_lag_days": [0, 45],
      "refund_reversal_method": "UNKNOWN", "citation_id": "0193e..." },
    { "rule_key": "partner_bonus", "reward_unit": "POINTS", "rate": "20", "rate_basis_amount": "200.00",
      "rate_semantics": "INCREMENTAL", "rounding_method": "FLOOR_BLOCKS", "reward_base": "CHARGED_AMOUNT",
      "cap_key": "partner_5x_cap", "priority": 10,
      "conditions": [ { "type": "MERCHANT_IN_SET", "operator": "REQUIRE", "params": { "set_key": "partners_5x" } } ],
      "citation_id": "0193e..." } ],
  "exclusion_rules": [ { "rule_key": "excl_fuel_wallet_rent_govt",
      "conditions": [ { "type": "TXN_TYPE_IN", "operator": "REQUIRE", "params": { "types": ["FUEL","WALLET_LOAD","RENT","GOVERNMENT"] } } ],
      "citation_id": "0193e..." } ],
  "caps": [ { "cap_key": "partner_5x_cap", "cap_unit": "POINTS", "cap_amount": "5000", "period": "CALENDAR_MONTH",
              "citation_id": "0193e...", "interpretation_note": "Applied to the bonus portion" } ],
  "merchant_sets": [ { "set_key": "partners_5x", "merchants": ["myntra","nykaa","reliance-digital","marks-and-spencer"] } ],
  "redemption_options": [ "…" ],
  "unmodelled_terms": [ { "description": "SmartBuy accelerated earning caps", "impact": "UNKNOWN", "citation_id": "…" } ] }
```
Errors: 409 `ILLEGAL_STATE_TRANSITION` if the version isn't DRAFT. 422 with per-path DSL errors.

#### `POST /api/v1/admin/rule-versions/{id}/approve` by the version's creator

```json
// 403
{ "type": ".../MAKER_CHECKER_VIOLATION", "title": "Approver must differ from author", "status": 403,
  "code": "MAKER_CHECKER_VIOLATION", "request_id": "01JF..." }
```

#### `POST /api/v1/admin/rule-versions/{id}/publish` (PUBLISHER, step-up)

```json
// request
{ "valid_from": "2026-05-15", "valid_to": null, "close_previous_version": true,
  "impact_report_acknowledged": "0193f-impact-run-id" }
// 200
{ "id": "0193...v5", "status": "PUBLISHED", "version": 5, "valid_period": "[2026-05-15,)",
  "content_hash": "c0de…", "previous_version": { "version": 4, "valid_to": "2026-05-15" },
  "audit_log_id": 88213 }
```
Errors: 409 `OVERLAPPING_VALIDITY`. 422 `MISSING_CITATIONS` / `GOLDEN_SCENARIOS_FAILED` (with the list).
