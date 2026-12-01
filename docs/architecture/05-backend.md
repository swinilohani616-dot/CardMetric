# Part 5: Backend Architecture

Covers section 11.

---

## 11. Backend Folder Structure

### 11.1 Repository layout (monorepo)

```text
cardmetric/
├── apps/
│   └── web/                         # Next.js app (user app + /admin route group), Section 19
├── backend/                         # FastAPI modular monolith
├── packages/
│   └── api-client/                  # GENERATED TypeScript client + zod schemas from backend OpenAPI
├── infra/
│   ├── docker-compose.yml           # local Postgres (+ optional mail catcher)
│   └── deploy/                      # Cloud Run service specs or Terraform (Section 21)
├── docs/
│   ├── architecture/                # this document set
│   └── runbooks/                    # incident, restore, rule-publication
└── .github/workflows/               # CI/CD (Section 21)
```

### 11.2 Backend layout

```text
backend/
├── pyproject.toml  uv.lock  alembic.ini  Dockerfile  .importlinter
├── migrations/
│   ├── env.py
│   └── versions/                    # hand-reviewed Alembic revisions
├── seeds/                           # versioned reference data: MCC codes, categories, tax rates
├── src/cardmetric/
│   ├── main.py                      # create_app(): middleware, routers, exception handlers, OpenAPI
│   ├── worker.py                    # Procrastinate app: registers tasks + periodic schedules
│   ├── api/
│   │   ├── deps.py                  # get_uow, current_user, current_admin(roles), clock, rate_limit
│   │   ├── errors.py                # DomainError -> RFC 9457 problem+json
│   │   ├── middleware.py            # request id, security headers, body-size limit, timing
│   │   └── v1/router.py             # mounts every module router under /api/v1
│   ├── core/
│   │   ├── config.py                # pydantic-settings (env-driven), feature flags
│   │   ├── money.py                 # Decimal context, quantize helpers, INR/lakh formatting for templates
│   │   ├── time.py                  # IST <-> UTC, Clock protocol (injected; engines take dates as inputs)
│   │   ├── ids.py                   # UUIDv7
│   │   ├── hashing.py               # canonical JSON + SHA-256 (input_hash, trace_hash, content_hash)
│   │   ├── logging.py               # structlog JSON, PII redaction filter
│   │   └── errors.py                # DomainError hierarchy with stable error codes
│   ├── db/
│   │   ├── base.py                  # DeclarativeBase, naming conventions
│   │   ├── session.py               # engine, UnitOfWork (one transaction per request/job)
│   │   └── types.py                 # INR / RewardQty / Rate column types, DATERANGE helpers
│   ├── security/
│   │   ├── jwt.py                   # JWKS cache + verification (user vs admin audience)
│   │   ├── principals.py            # CurrentUser, CurrentAdmin, Role enum, maker-checker helper
│   │   ├── encryption.py            # envelope encryption (per-user DEK via KMS), crypto-shred
│   │   ├── ratelimit.py             # token buckets (in-process; Postgres backend when scaled)
│   │   └── sensitive_input.py       # card-number (Luhn) detector for free text
│   ├── modules/                     # one package per bounded context
│   │   ├── identity/                # users, consents, DSRs, deletion job
│   │   ├── user_cards/
│   │   ├── knowledge/               # catalogue, rule versions, publish workflow, RuleSet loader + cache
│   │   ├── merchants/               # merchants, channels, MCC evidence, offers (verified + user-asserted)
│   │   ├── optimizer/               # scenario orchestration, persistence of results/traces
│   │   ├── transactions/            # purchases, adjustments, predictions, cap re-allocation
│   │   ├── verification/            # actual rewards, statement summaries, reconciliation runs
│   │   ├── portfolio/               # snapshots, spend profiles
│   │   ├── advisor/                 # advisor runs, recommendations, cooldowns
│   │   ├── ingestion/               # source watches, documents, citations, change detection, extraction jobs
│   │   └── admin/                   # admin-only routers composing knowledge/merchants/ingestion facades
│   ├── engines/                     # PURE: no DB, no network, no clock, no randomness
│   │   ├── rules/                   # DSL models (versioned), tri-state condition evaluators, registry
│   │   ├── rewards/                 # earn, exclusive groups, rounding, caps (+ overflow), fees, GST
│   │   ├── offers/                  # compatible sets, benefit computation, dominance pruning
│   │   ├── emi/                     # amortisation schedule, GST on interest, no-cost EMI
│   │   ├── valuation/               # profiles, fee drag, waterfall
│   │   ├── ranking/                 # three rankings, confidence, sensitivity analysis
│   │   ├── reconciliation/          # hypotheses, tolerance, decision procedure
│   │   ├── portfolio/               # category coverage, overlaps
│   │   ├── advisor/                 # candidate simulation, net benefit
│   │   ├── explain/                 # deterministic explanation templates
│   │   └── trace/                   # TraceBuilder + trace JSON schema (versioned)
│   ├── ai/
│   │   ├── client.py                # LlmClient protocol + Anthropic implementation
│   │   ├── prompts/                 # extract_card_rules/v1.md, narrate/v1.md ... (versioned, reviewed)
│   │   ├── schemas.py               # ExtractionOutput, ExplanationDraft
│   │   ├── validators.py            # quote-in-document, numbers-in-quote, range sanity
│   │   ├── guard.py                 # numeric/name/forbidden-phrase guard for narration
│   │   └── evals/                   # evaluation set manifests + runner (Batches API)
│   ├── integrations/
│   │   ├── storage.py               # ObjectStore protocol: GCS + local filesystem (dev/tests)
│   │   ├── kms.py                   # KeyManager protocol: Cloud KMS + local fake
│   │   ├── email.py                 # Mailer protocol
│   │   ├── fetch.py                 # SSRF-safe fetcher for registered sources (allowlist, no private IPs)
│   │   └── pdf.py                   # text + page map extraction (pypdf/pdfplumber)
│   └── tasks/
│       ├── registry.py              # task names -> module task functions
│       └── schedules.py             # cron: change checks, reminders, purges, advisor, audit-chain verify
└── tests/
    ├── unit/                        # engines (bulk of tests), services with fakes
    ├── property/                    # Hypothesis invariants for engines
    ├── golden/                      # YAML scenarios (verified rules + expected outputs) + runner
    ├── integration/                 # real Postgres: constraints, triggers, repositories, migrations
    ├── api/                         # TestClient, IDOR matrix, Schemathesis contract fuzzing
    └── conftest.py
```

### 11.3 Anatomy of a module

```text
modules/transactions/
├── api.py          # PUBLIC facade for other modules: Protocol + implementation (only import surface)
├── router.py       # HTTP endpoints -> service calls (no SQL, no business rules)
├── schemas.py      # request/response Pydantic models (API contract)
├── service.py      # use cases: record(), add_adjustment(), predict(); owns transactions & authz
├── repository.py   # SQLAlchemy queries; every method takes user_id for user-owned tables
├── models.py       # SQLAlchemy ORM classes for this module's tables
├── tasks.py        # background jobs owned by this module (e.g. re-predict after back-dated insert)
└── errors.py       # module-specific DomainErrors (stable codes)
```

### 11.4 Separation of concerns, and how it is enforced

| Concern | Lives in | Must not | Enforced by |
|---|---|---|---|
| HTTP routes | `modules/*/router.py`, `api/` | Contain SQL or business rules | import-linter: routers may not import `repository`. Code review |
| Business logic / orchestration | `modules/*/service.py` | Talk HTTP. Format responses | Unit tests with fake repositories |
| Calculations | `engines/` | Import `db`, `modules`, `integrations`, `ai`, `api`. Use `float`. Read the clock | import-linter "forbidden" contract. Ruff rule banning `float(`. Tests pass `date`s explicitly |
| Database access | `modules/*/repository.py`, `db/` | Be called from routers or engines | import-linter |
| External integrations | `integrations/` behind protocols | Be imported by engines | import-linter. Protocols faked in tests |
| AI processing | `ai/`, called only by `ingestion` (and later `optimizer.narration`) | Write knowledge tables or call publish | import-linter (`ai` cannot import `modules.knowledge`). Publish service checks `CurrentAdmin` |
| Cross-module calls | `modules/X/api.py` | Import another module's internals | import-linter "layers/independence" contracts |

```ini
# .importlinter (excerpt)
[importlinter:contract:engines-are-pure]
name = Engines import nothing stateful
type = forbidden
source_modules = cardmetric.engines
forbidden_modules = cardmetric.db, cardmetric.modules, cardmetric.integrations, cardmetric.ai, cardmetric.api

[importlinter:contract:ai-cannot-publish]
name = AI layer cannot reach the knowledge module
type = forbidden
source_modules = cardmetric.ai
forbidden_modules = cardmetric.modules.knowledge
```

### 11.5 Dependency injection

- **Request scope** via FastAPI `Depends`: `get_uow()` (session + transaction, committed on success, rolled back on exception), `current_user()` / `current_admin(Role.REVIEWER)`, `clock()` (system clock; frozen in tests), `rate_limit("optimize")`.
- **Service factories** build services from injected repositories and integrations:
  ```python
  def get_optimizer(uow = Depends(get_uow), clock = Depends(get_clock)) -> OptimizerService:
      return OptimizerService(knowledge=KnowledgeApi(uow), merchants=MerchantsApi(uow),
                              cards=UserCardsApi(uow), txns=TransactionsApi(uow),
                              repo=OptimizerRepository(uow), clock=clock)
  ```
- **Engines get data, not dependencies.** The service loads `RuleSet`s, offers and usage, then calls pure functions. That is what makes them deterministic.
- **Tests** override dependencies (`app.dependency_overrides`) with fakes, a frozen clock, and a test DB.

### 11.6 Validation layers

1. **Schema (API boundary):** Pydantic strict models with `extra="forbid"`, length limits, `Decimal` bounds (`gt=0, le=10_000_000`), enums, date ranges, the Luhn detector on free text.
2. **Domain (service):** ownership, state transitions (e.g. reconciliation, rule-version lifecycle), cross-field rules (refunds ≤ charged amount, actual-reward unit matches the program), maker-checker.
3. **Database (last line):** CHECK constraints, FKs, exclusion constraints, immutability triggers, exclusive-arc checks.

### 11.7 Error handling

```python
class DomainError(Exception):
    code: str; status: int; title: str
class NotFound(DomainError):            code, status = "NOT_FOUND", 404
class RulesUnavailable(DomainError):    code, status = "RULES_UNAVAILABLE_FOR_DATE", 422
class MakerCheckerViolation(DomainError): code, status = "MAKER_CHECKER_VIOLATION", 403
class IdempotencyConflict(DomainError): code, status = "IDEMPOTENCY_KEY_REUSED", 409
class SensitiveDataDetected(DomainError): code, status = "SENSITIVE_DATA_DETECTED", 422
```

Responses use `application/problem+json`:

```json
{"type": "https://docs.cardmetric.example/errors/RULES_UNAVAILABLE_FOR_DATE",
 "title": "Card rules not available for this date", "status": 422,
 "code": "RULES_UNAVAILABLE_FOR_DATE",
 "detail": "No verified rules for SBI SimplyCLICK on 2019-03-01.", "request_id": "01JF..."}
```

Unexpected exceptions return a 500 with `request_id` only. The details go to Sentry (PII-scrubbed). Engine errors such as `RuleSchemaError` are treated as bugs: alert and fail closed for that card. The card is shown as UNSUPPORTED with "temporarily unavailable"; the response never shows a guessed number.

### 11.8 API versioning

- The major version is in the URL: `/api/v1`. Additive changes (new fields, new endpoints) are non-breaking. Clients ignore unknown fields.
- A breaking change means a new router `/api/v2` alongside v1. v1 responses carry `Deprecation` and `Sunset` headers. There is at least 90 days of overlap (the only client is our web app, so in practice this is short).
- **Independent version axes:** `engine_version` (calculation semantics, recorded in every trace), `trace_schema_version`, `rules_schema_version` (DSL) and `notice_version` (privacy). Changing one doesn't force a change to another.
- CI fails if the OpenAPI schema changes without the generated client being regenerated and committed.

### 11.9 Concurrency and transactions

- One unit of work per request or job.
- Rule publication runs at `SERIALIZABLE` and retries on serialization failure.
- Cap re-allocation takes `pg_advisory_xact_lock(hash(user_card_id, period))`.
- Idempotency keys for unsafe POSTs are stored with the response hash for 24 hours.
- Jobs are idempotent (keyed by entity id + version) because the queue delivers at least once.
