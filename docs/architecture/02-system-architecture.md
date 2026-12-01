# Part 2: High-Level and Detailed System Architecture

Covers sections 6 and 7.

---

## 6. High-Level System Architecture

### 6.1 Shape of the system

A **modular monolith**: one FastAPI codebase, deployed as two process types from the **same container image**:

- `api`: serves HTTP requests.
- `worker`: runs background jobs and schedules from a PostgreSQL-backed queue.

PostgreSQL is the only stateful core component. Object storage holds documents and files. Everything else is a managed external service.

```mermaid
flowchart TB
    subgraph Clients
        WEB["Next.js web app (user)"]
        ADM["Next.js /admin route group (analysts)"]
    end
    subgraph Identity["Managed identity provider"]
        IDP["OIDC: email OTP, Google Sign-In (identity scopes only), admin MFA"]
    end
    subgraph Backend["FastAPI modular monolith - one image"]
        API["api process: REST /api/v1"]
        WRK["worker process: jobs + schedules"]
        subgraph Mods["Modules"]
            ID["identity and consent"]
            UC["user cards"]
            KB["knowledge base"]
            MER["merchants and offers"]
            OPT["optimizer"]
            TXN["transactions"]
            VER["verification"]
            POR["portfolio"]
            ADV["advisor"]
            ING["ingestion"]
        end
        subgraph Eng["Pure engines - no I/O"]
            RULES["rules + rewards"]
            OFF["offers"]
            VAL["valuation"]
            EMI["emi"]
            RANK["ranking"]
            REC["reconciliation hypotheses"]
            TRC["trace builder"]
        end
        AIL["AI adapter: extraction, narration with guards"]
    end
    PG[("PostgreSQL: data + job queue")]
    OBJ[("Object storage: source documents, receipts later")]
    LLM["LLM API - admin extraction in MVP"]
    MAIL["Transactional email"]
    OBS["Error tracking + logs + uptime"]
    SRC["Official bank and merchant sources"]

    WEB -->|HTTPS + bearer JWT| API
    ADM -->|HTTPS + admin JWT| API
    WEB --> IDP
    ADM --> IDP
    API -->|JWKS verify| IDP
    API --> Mods
    WRK --> Mods
    Mods --> Eng
    Mods --> PG
    WRK --> PG
    ING --> OBJ
    ING --> AIL
    AIL --> LLM
    WRK -->|polite scheduled fetch of registered URLs| SRC
    WRK --> MAIL
    API --> OBS
    WRK --> OBS
```

### 6.2 Request path for the core use case

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Router /api/v1/optimizations
    participant S as OptimizerService
    participant K as KnowledgeService
    participant M as MerchantOfferService
    participant E as Engines (pure)
    participant D as PostgreSQL
    B->>R: POST scenario (merchant, amount, date, cards, modes)
    R->>R: authenticate, validate (Pydantic), rate limit
    R->>S: optimize(user, scenario)
    S->>M: resolve_merchant + candidate_offers(date, merchant, cards)
    M->>D: read merchants, channels, MCC evidence, offers
    S->>K: rule_sets_for(card_products, date, known_at=now)
    K->>D: read published rule versions (in-process cache by version id)
    S->>E: evaluate_options(context, rule_sets, offers, valuation_profile)
    E-->>S: option results + traces (deterministic)
    S->>E: rank + sensitivity
    S->>D: insert scenario, results, traces (one transaction)
    S-->>R: OptimizationResponse
    R-->>B: 201 JSON (decimal strings)
```

### 6.3 Layering rules (enforced by import-linter in CI)

```mermaid
flowchart TD
    L1["api routers - HTTP only"] --> L2["module services - orchestration, transactions, authorization"]
    L2 --> L3["engines - pure functions over immutable inputs"]
    L2 --> L4["repositories - SQLAlchemy queries"]
    L2 --> L5["integrations - storage, email, LLM, fetch"]
    L4 --> L6["db models"]
    L3 -.->|forbidden| L4
    L3 -.->|forbidden| L5
    L1 -.->|forbidden| L4
```

1. **Routers** parse and validate HTTP input, call one service method, and map the result to a response schema. No SQL and no business rules.
2. **Services** own transactions, authorization checks (does this user own this resource?), and orchestration. Modules call each other *only* through each module's public `api.py` facade.
3. **Engines** are pure: immutable Pydantic/dataclass inputs in, results plus trace out. No database, no clock (the date is an input), no randomness, no network. This makes them deterministic and exhaustively testable.
4. **Repositories** are the only place that writes SQL. Every user-scoped query takes a `user_id` argument; there is no "get by id" without an owner on user tables.
5. **Integrations** wrap third parties behind protocols so they can be faked in tests and swapped later.

### 6.4 How modules could be extracted later

Each module has its own tables (no cross-module foreign keys except to stable reference tables), its own `api.py` facade and its own router. To extract one:

1. Replace the in-process facade with an HTTP/gRPC client that implements the same protocol.
2. Move the module's tables to their own database (references to other modules are already plain IDs).
3. Replace synchronous cross-module writes with outbox events (the `domain_events` outbox table can be added when needed).

Likely first extraction candidates, *only if load demands it*: the **ingestion/AI worker** (bursty, CPU and network heavy) and the **optimizer engine** (stateless, CPU-bound, easy to scale horizontally). Neither is needed for the MVP.

---

## 7. Detailed Module Architecture

Each module below follows the same template. "Exposes" means the facade or HTTP endpoints; the full endpoint specification is in [06-api.md](06-api.md).

### 7.1 Frontend (Next.js)

| Aspect | Design |
|---|---|
| Responsibility | Purchase-intelligence UI for users. Rule-operations UI for analysts. No business calculation in the browser |
| Inputs | User actions. API responses (money as decimal strings) |
| Outputs | Typed API calls generated from the backend's OpenAPI schema |
| Internal logic | Form validation (zod), server-state caching (TanStack Query), formatting of INR in the Indian numbering system (lakh/crore), rendering traces |
| Dependencies | Backend API, identity provider SDK |
| Data stored | Nothing persistent beyond the auth session. No user financial data in localStorage |
| Failure cases | Expired session → silent refresh, then redirect to sign-in. API 5xx → retry with backoff for GETs only. A stale-rules warning is rendered from API flags |

Details in [13-frontend.md](13-frontend.md).

### 7.2 Backend API layer

| Aspect | Design |
|---|---|
| Responsibility | HTTP boundary: routing, validation, authentication, rate limiting, error mapping, API versioning (`/api/v1`) |
| Inputs | JSON requests with a JWT bearer token. `Idempotency-Key` on unsafe POSTs |
| Outputs | JSON responses. Errors as RFC 9457 `application/problem+json` |
| Internal logic | FastAPI dependency injection: `get_db_session`, `current_user`, `current_admin(role)`, `rate_limit(bucket)`. Request IDs. Structured logging without personal data |
| Dependencies | All module services |
| Failure cases | Validation → 422 with field errors. Ownership failure → 404 (do not reveal that the resource exists). Rate limit → 429 with `Retry-After`. Unexpected → 500 with request ID, details only in error tracking |

### 7.3 Authentication and authorization

| Aspect | Design |
|---|---|
| Responsibility | Prove identity (delegated to a managed OIDC provider). Map the identity to `users` / `admin_users`. Enforce access |
| Inputs | A JWT signed by the identity provider |
| Outputs | `CurrentUser` / `CurrentAdmin` principal objects |
| Internal logic | Verify the signature against cached JWKS, plus `iss`, `aud`, `exp`, `nbf`. User and admin tokens use **different audiences**. Admin tokens must assert MFA (`amr` claim) and are checked against `admin_users.roles`. Users are created just-in-time on first login, after consent |
| Authorization model | Users: ownership (`resource.user_id == principal.id`) enforced in repositories. Admins: RBAC with roles `EDITOR`, `REVIEWER`, `PUBLISHER`, `SUPPORT`, `SUPERADMIN`, plus **maker-checker**: the approver of a rule version must differ from its author |
| Data stored | `users.auth_subject`, `admin_users`. No passwords anywhere in our system |
| Failure cases | Identity provider outage → existing sessions keep working until the token expires, new logins fail (status page). JWKS rotation → refetch on an unknown `kid` |

### 7.4 Card profile service (user cards)

| Aspect | Design |
|---|---|
| Responsibility | Which catalogue cards a user holds, plus the few per-card facts the engine needs |
| Inputs | `card_product_id`, nickname, optional `statement_day`, `anniversary_month`, `holding_since` |
| Outputs | `UserCard` list. Each card is resolved to the current product status (for example "discontinued for new applicants, rules still supported") |
| Internal logic | Validates that the product exists and is not `RETIRED`. Removing a card is a status change (`REMOVED`), so historical transactions keep their reference |
| Exposes | `list_user_cards(user)`, `add_card(...)`, `update_card(...)`, `remove_card(...)` |
| Consumes | Knowledge service (product lookup) |
| Data stored | `user_cards` (no number, no last four digits, no expiry) |
| Failure cases | Product retired → still shown, with "rules no longer maintained" and lower confidence. Duplicate nickname → 409 |

### 7.5 Card knowledge service

| Aspect | Design |
|---|---|
| Responsibility | The single source of truth for card economics, with versioning and provenance |
| Inputs | Admin drafts and publish actions. Read queries `(card_product_id, on_date, known_at)` |
| Outputs | An immutable `RuleSet` object: earn rules, conditions, caps, merchant/MCC sets, fees, redemption options, expiry, unmodelled terms, citations, `content_hash` |
| Internal logic | **Bitemporal lookup**: the version whose `valid_period` contains `on_date` *and* whose knowledge interval contains `known_at`. Publication checks: every rule has a citation, no overlapping valid periods, schema valid, golden scenarios pass. Published versions are cached in-process, keyed by version id (they are immutable, so the cache needs no invalidation, only eviction) |
| Exposes | `get_rule_set(product_id, on_date, known_at=None)`, `get_versions(product_id)`, `diff(version_a, version_b)`. Admin: `create_draft`, `update_draft`, `submit`, `approve`, `publish`, `withdraw` |
| Consumes | Ingestion (source documents, citations), Audit |
| Data stored | `issuers`, `reward_programs`, `card_products`, `card_rule_versions`, `reward_rules`, `reward_conditions`, `reward_caps`, `rule_merchant_sets`, `rule_mcc_sets`, `card_fee_rules`, `redemption_options`, `source_citations` |
| Failure cases | No version for the date → `UNSUPPORTED_DATE` (the optimizer shows the card as "rules not available for this date"). Version stale (last verified more than N days ago) → returned with a `stale` flag. Draft fails validation → publish refused with reasons |

### 7.6 Merchant and offer service

| Aspect | Design |
|---|---|
| Responsibility | Merchant identity, channels, MCC evidence, verified offers and user-asserted offers |
| Inputs | Search text, merchant or channel ids, date, card products, payment mode |
| Outputs | `MerchantContext` (merchant, channel, category, `mcc_candidates` with confidence) and `OfferCandidate` lists |
| Internal logic | Alias search with trigram matching. MCC evidence is ranked `CONFIRMED > LIKELY > POSSIBLE`. Offer lookup filters by validity window, merchant, and issuer/product/network eligibility. User-asserted offers are visible only to their author and expire automatically |
| Exposes | `search_merchants(q)`, `resolve(merchant_id or raw_name, channel)`, `candidate_offers(ctx, cards, mode)`. Admin: offer CRUD, publish, withdraw |
| Data stored | `merchants`, `merchant_aliases`, `merchant_channels`, `merchant_mcc_evidence`, `mcc_codes`, `spend_categories`, `merchant_offers`, `offer_conditions`, `offer_compatibility` |
| Failure cases | Unknown merchant → category-only context, every MCC condition UNKNOWN, confidence lowered. Expired offer → excluded automatically. User-asserted offer is malformed → validation error that names the field |

### 7.7 Purchase optimization service

| Aspect | Design |
|---|---|
| Responsibility | Orchestrate one comparison: build the context, fetch rules and offers, call the engines, persist results and traces, return rankings |
| Inputs | `PurchaseScenarioIn` (merchant, amount, date, payment modes, user card ids, optional user facts, optional cap-usage overrides, optional user-asserted offers, valuation profile) |
| Outputs | `OptimizationResult`: per-option results, three rankings, decision-critical questions, warnings |
| Internal logic | See Section 13. Options = card × payment mode × maximal compatible offer set. Three modes per option (expected, worst case, best case). Sensitivity check over unknown facts |
| Exposes | `optimize(user or anonymous, scenario)`, `get_result(id)`, `get_trace(result_id)` |
| Consumes | Card profile, knowledge, merchant/offer, transactions (cap usage from recorded transactions), valuation engine, rules engine, ranking engine |
| Data stored | `purchase_scenarios`, `purchase_results`, `calculation_traces` |
| Failure cases | No supported cards → a 200 with an empty ranking and an explanation (not an error). Engine exception → 500, logged with the scenario hash. Must never return a partial ranking without flagging it. Too many offer combinations (more than 10 candidate offers) → greedy fallback plus a warning |

### 7.8 Reward calculation engine (pure)

| Aspect | Design |
|---|---|
| Responsibility | Given a `RuleSet`, a fully specified `TransactionContext` and a fact-resolution mode, compute discounts, fees, points and cashback with a trace |
| Inputs | `RuleSet`, `TransactionContext` (amount, date, merchant context, payment mode, user facts, cap usage), `Mode` (EXPECTED / WORST / BEST) |
| Outputs | `EarnResult` (points, cashback, per-rule breakdown, caps hit, exclusions triggered, assumptions) and trace steps |
| Internal logic | Three-valued condition evaluation → exclusions → exclusive-group resolution → reward base → rate and rounding → per-transaction cap → period cap with headroom → totals. All arithmetic in `Decimal` with an explicit context |
| Exposes | `evaluate_earn(rule_set, ctx, mode) -> EarnResult` and `evaluate_fees(...)` |
| Data stored | None (pure) |
| Failure cases | Unknown condition type (schema mismatch) → `RuleSchemaError`. This is a programming or data error and must fail loudly in tests and at publish time, never at runtime in production |

### 7.9 Point valuation engine (pure)

| Aspect | Design |
|---|---|
| Responsibility | Convert reward units into a rupee value with a documented method |
| Inputs | Quantity, the program's redemption options (from the rule set), internal unit-value estimates (for airline/hotel units), valuation profile, user preferences |
| Outputs | `Valuation` (₹ value, ₹/point used, option chosen, fee drag, warnings such as "below minimum redemption", "restricted to Amazon") |
| Internal logic | Section 14 |
| Data stored | None (pure). Reads `redemption_options`, `unit_value_estimates`, `user_valuation_preferences` through the service |
| Failure cases | No available redemption option → value 0 with warning `NO_REDEMPTION_OPTION`. A user custom value above the documented maximum → clamped, with a warning |

### 7.10 Transaction recording service

| Aspect | Design |
|---|---|
| Responsibility | Record the purchases users choose to report, plus adjustments (refunds, reversals). Create expected-reward predictions |
| Inputs | `TransactionIn` (user card, amount charged, date, merchant, payment mode, optional scenario/result link, optional MCC if the user saw it on a statement, notes) |
| Outputs | Transaction with its current prediction and reconciliation status |
| Internal logic | Idempotent create (`Idempotency-Key`). Prediction = engine run with the **rule version valid on the transaction date** (or on the posting date when the rule says `applies_by = POSTING_DATE`) and cap usage from other recorded transactions in the same cap period, ordered by date and then creation time. Back-dated inserts trigger re-prediction for later transactions in the same cap period (new rows, never updates) |
| Exposes | `record`, `update_facts` (creates a new prediction), `add_adjustment`, `list`, `get`, `delete` (hard delete, user's right) |
| Consumes | Knowledge service, rules engine, valuation engine, verification module |
| Data stored | `user_transactions`, `transaction_adjustments`, `reward_predictions` |
| Failure cases | Card removed after purchase → still allowed (historical). Date before any published version → prediction `UNSUPPORTED_DATE`, reconciliation `INSUFFICIENT_INFORMATION`. Duplicate submit → same response through idempotency |

### 7.11 Reward reconciliation engine

| Aspect | Design |
|---|---|
| Responsibility | Compare actual against expected rewards. Classify the result. Explain it. Ask for missing facts |
| Inputs | Current prediction, actual rewards, adjustments, cap-period transactions, rule set for the transaction date, adjacent rule versions near boundaries, user answers to earlier questions |
| Outputs | `Reconciliation` (status, cause codes, confidence, evaluated hypotheses, pending questions, report) |
| Internal logic | Section 15. Tolerance-aware matching. Library of deterministic hypotheses, each re-running the rules engine with one changed premise. Statement-level reconciliation for aggregate actuals |
| Exposes | `reconcile_transaction(txn_id)`, `reconcile_statement(summary_id)`, `answer_question(reconciliation_id, answer)` |
| Data stored | `reward_reconciliations` (append-only, so the history is the table itself) |
| Failure cases | Actual entered before the posting window ends and below expected → `AWAITING_REWARDS` with the note "bonus may still post". Conflicting actual entries → validation asks the user to confirm which is correct |

### 7.12 Portfolio intelligence service

| Aspect | Design |
|---|---|
| Responsibility | Describe the user's existing card strategy against their spending: category mix, card usage, coverage quality, overlaps, gaps |
| Inputs | Recorded transactions (last 3–12 months), declared spend profile, the user's cards' current rule sets, the catalogue's best rates per category |
| Outputs | `PortfolioSnapshot` (category spend, effective return rate per category with the best card held, best achievable from catalogue, gap in ₹/year, overlaps, data sufficiency) and **missed benefits on held cards**: each recorded purchase re-evaluated with the user's *other* held cards under the rules valid on its date, summed where another held card would have returned more |
| Internal logic | Deterministic aggregation. Coverage = engine-evaluated return for a representative transaction in each category with each held card. The LLM may narrate under the numeric guard (Phase 4) |
| Data stored | `portfolio_snapshots`, `spend_profiles` |
| Failure cases | Too few transactions → a snapshot with `data_sufficiency = LOW` and a prompt to fill in the spend profile, without strong conclusions |

### 7.13 Card recommendation service (Card Advisor)

| Aspect | Design |
|---|---|
| Responsibility | Decide whether a catalogue card would add material net annual value |
| Inputs | Portfolio snapshot, spend basis, published candidate cards, thresholds, cooldowns, user dismissals |
| Outputs | `CardRecommendation` (type `ADD_CARD` or `NO_CHANGE`, net benefit with its breakdown, confidence, official links) |
| Internal logic | Simulation in Section 5.5 (Workflow D). Threshold: net benefit ≥ max(₹1,500, 0.5% of annual spend basis) and confidence ≥ MEDIUM (configurable; [Assumption] the starting values need tuning). Cooldown 90 days per candidate. At most one active `ADD_CARD` recommendation at a time |
| Data stored | `advisor_runs`, `card_recommendations` |
| Failure cases | Candidate's rules stale → excluded. Official apply URL missing → recommendation still shown with T&C link only, flagged for the analyst |

### 7.14 AI and document processing layer

| Aspect | Design |
|---|---|
| Responsibility | Narrow AI tasks: (1) draft rule candidates from official documents, (2) summarise document changes for reviewers, (3) later: narrate traces and insights under guards, (4) later: OCR for receipts with user confirmation |
| Inputs | Document bytes/text (public bank documents), trace JSON (no user identifiers) |
| Outputs | Validated structured candidates with quotes. Narrations that pass the guard |
| Internal logic | Section 16. Structured outputs against a JSON schema. Deterministic quote verification. Numeric guard on narration. Prompts and model id versioned and recorded per job |
| Dependencies | LLM provider API, PDF text extraction library, object storage |
| Data stored | `extraction_jobs`, `extraction_candidates` |
| Failure cases | Provider down or refusal → job `FAILED`/`NEEDS_MANUAL`, and the analyst enters the rules manually (nothing is blocked). Schema-invalid output → one retry, then `NEEDS_MANUAL`. Quote not found → candidate marked RED and cannot be accepted without an edit and a reviewer note |

### 7.15 Database

PostgreSQL 16+ (17 or 18 recommended). It is the single system of record **and** the job queue. Schema in [04-database.md](04-database.md). Key features used: `NUMERIC` for money, `daterange` + `btree_gist` exclusion constraints for non-overlapping rule versions, JSONB for typed condition parameters and traces, `pg_trgm` for merchant search, triggers that block updates to published or immutable rows.

### 7.16 External data sources

| Source | Use | Access method | MVP |
|---|---|---|---|
| Issuer product pages, T&C PDFs, MITC documents | Card rules and fees | Manual upload, or polite scheduled fetch of *registered* official URLs where robots.txt and the site's terms permit (Section 17) | Yes |
| Issuer and merchant offer pages | Offers | Admin curation. User-asserted offers | Yes |
| MCC reference list | Category mapping | Public MCC lists from card network documentation (admin-maintained reference table) | Yes |
| Affiliate or product APIs (for example Amazon PA-API) | Price lookups | Only under each program's terms and eligibility (Section 17) | No (Phase 5) |
| Account Aggregator, Gmail, bank partnerships | Transaction import | Requires regulated status, partnerships or security assessments (Section 18) | No |

### 7.17 Admin system

| Aspect | Design |
|---|---|
| Responsibility | Rule operations: source registry, drafts, review, publication, offers, merchant/MCC evidence, extraction review, audit viewer, user support (strictly limited) |
| Inputs | Analyst actions |
| Outputs | Published, versioned knowledge |
| Internal logic | Maker-checker workflow (`DRAFT → IN_REVIEW → APPROVED → PUBLISHED`). Field-level diff against the previous version. Golden-scenario regression run before publishing. Side-by-side document viewer with highlighted quotes |
| Access | Separate admin identity realm. MFA required. Roles as in 7.3. Admins **cannot** browse user transactions. Support access to one user's data needs a ticket reference, is time-boxed, and is fully audited |
| Data stored | `admin_users`, `audit_logs`, plus the knowledge tables |
| Failure cases | An approver tries to approve their own draft → 403 `MAKER_CHECKER_VIOLATION`. Publishing a version that overlaps an existing published period without a supersede reason → 409 |

### 7.18 Identity, consent and privacy service

| Aspect | Design |
|---|---|
| Responsibility | User profile, consent ledger for each purpose, data export, deletion, retention jobs |
| Inputs | Consent grants and withdrawals, export and delete requests |
| Outputs | Consent state, export bundle (JSON), deletion confirmation |
| Internal logic | Consent is append-only (the latest row per purpose wins). Withdrawing consent stops the related processing immediately (for example, it cancels scheduled reminder emails). Deletion is a job that hard-deletes user rows in dependency order, deletes objects, and crypto-shreds the per-user data key so encrypted fields in backups become unreadable (Section 18) |
| Data stored | `users`, `user_consents`, `data_subject_requests` |
| Failure cases | Deletion job partially fails → retried idempotently. The request stays `IN_PROGRESS` and is alerted after 24 hours |

### 7.19 Module interaction map

```mermaid
flowchart LR
    OPT["optimizer"] --> KB["knowledge"]
    OPT --> MER["merchants and offers"]
    OPT --> UC["user cards"]
    OPT --> TXN_R["transactions: cap usage read"]
    TXN["transactions"] --> KB
    TXN --> MER
    TXN --> UC
    VER["verification"] --> TXN
    VER --> KB
    POR["portfolio"] --> TXN
    POR --> KB
    POR --> UC
    ADV["advisor"] --> POR
    ADV --> KB
    ING["ingestion"] --> KB
    ADM["admin routers"] --> KB
    ADM --> MER
    ADM --> ING
    ID["identity and consent"]
    OPT --> ENG(["engines"])
    TXN --> ENG
    VER --> ENG
    POR --> ENG
    ADV --> ENG
```

Rules: no cycles. `knowledge` and `merchants` depend on nothing user-related. `engines` depend on nothing. `identity` is consumed by everything only through the auth dependency, never through imports.
