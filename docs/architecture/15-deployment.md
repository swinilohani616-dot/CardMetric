# Part 15: Deployment and DevOps

Covers section 21. Vendor and region facts are in [appendix-sources.md](appendix-sources.md) §B.

---

## 21. Deployment Architecture

### 21.1 Environments

| Environment | Purpose | Data | Deployed by |
|---|---|---|---|
| Local | Development | Synthetic seed data + golden fixtures | Developer |
| CI | Tests | Ephemeral Postgres per job | GitHub Actions |
| Preview (frontend) | Per-PR UI review | Points at staging API | Vercel preview deployments |
| Staging | Integration, E2E, admin rehearsal, restore drills | Synthetic users. **A copy of production knowledge base** (non-personal) | Auto on merge to `main` |
| Production | Users | Real | Manual approval in a GitHub Environment |

**Production personal data never leaves production.** Staging receives only knowledge tables (rules, offers, sources), which contain no personal data.

### 21.2 Local development

```yaml
# infra/docker-compose.yml (sketch)
services:
  db:
    image: postgres:17
    environment: { POSTGRES_PASSWORD: dev, POSTGRES_DB: cardmetric }
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]
volumes: { pgdata: {} }
```

- **Backend:** `uv run alembic upgrade head && uv run python -m seeds.load && uv run uvicorn cardmetric.main:app --reload`.
- **Worker:** `uv run procrastinate --app=cardmetric.worker.app worker`.
- **Web:** `pnpm --filter web dev`.
- **Fakes for integrations:** local-filesystem object store, in-memory KMS fake (with a fixed dev key), console mailer. For the IdP, use its local emulator if it has one, or a dev-only JWT signer enabled by `APP_ENV=local`. The LLM adapter defaults to a recorded-response fake. Set `LLM_MODE=live` to call the real API.
- **No MinIO.** Its community repository is archived and unmaintained [Verified]. The filesystem adapter is enough locally, and staging uses a real bucket.

### 21.3 Container image

- One multi-stage `Dockerfile` for `backend/`: `uv sync --frozen --no-dev`, a slim Python base pinned by digest, a non-root user, and no compilers in the final stage.
- The **same image** runs three commands: `api` (uvicorn), `worker` (Procrastinate) and `migrate` (Alembic, as a one-off job).
- SBOM generated at build. Image scanned in CI.

### 21.4 Environment variables (configuration)

| Variable | Example | Notes |
|---|---|---|
| `APP_ENV` | `production` | local / ci / staging / production |
| `DATABASE_URL` | `postgresql+psycopg://...` | From Secret Manager |
| `DB_POOL_SIZE` | `10` | Per instance |
| `IDP_ISSUER_USER`, `IDP_AUDIENCE_USER` | | User tenant |
| `IDP_ISSUER_ADMIN`, `IDP_AUDIENCE_ADMIN` | | Admin tenant (MFA required) |
| `KMS_KEY_USER_DATA`, `KMS_KEY_RETENTION` | resource names | Envelope encryption KEKs |
| `GCS_BUCKET_DOCUMENTS`, `GCS_BUCKET_RECEIPTS`, `GCS_BUCKET_RETENTION` | | Private buckets, Mumbai region |
| `LLM_PROVIDER`, `LLM_MODEL_EXTRACTION`, `ANTHROPIC_API_KEY` | `anthropic`, `claude-opus-5-5` | Key from Secret Manager |
| `LLM_MODE` | `live` / `fake` | |
| `MAIL_PROVIDER_API_KEY`, `MAIL_FROM` | | |
| `SENTRY_DSN` | | PII scrubbing on |
| `CORS_ORIGINS` | `https://app.example.in` | |
| `RATE_LIMITS` | JSON | Per bucket |
| `FEATURE_FLAGS` | `{"ai_narration": false}` | Overridable from the DB config table |
| `RULES_FRESHNESS_DAYS` | `90` | Stale threshold |

Frontend (public, build-time): `NEXT_PUBLIC_API_BASE_URL`, `NEXT_PUBLIC_IDP_*`. **No secrets in `NEXT_PUBLIC_*`.**

### 21.5 Recommended economical MVP deployment

```mermaid
flowchart LR
    U["Users (India)"] --> V["Vercel (Pro): Next.js; functions in bom1 Mumbai"]
    U --> IDP["Managed IdP"]
    V -->|HTTPS| LB["Cloud Run: api (asia-south1 Mumbai), min 1 instance"]
    subgraph GCP["Google Cloud - asia-south1 Mumbai"]
        LB --> SQL[("Cloud SQL PostgreSQL, private IP, PITR")]
        W["Cloud Run: worker (always-on CPU, 1 instance)"] --> SQL
        LB --> GCS[("Cloud Storage: documents, retention")]
        W --> GCS
        LB --> KMS["Cloud KMS + Secret Manager"]
        W --> KMS
        LOG["Cloud Logging (regional bucket, 400-day retention) + Monitoring"]
        AR["Artifact Registry (Mumbai)"]
    end
    W --> LLM["Claude API (admin extraction)"]
    W --> MAIL["Email provider"]
    LB --> SEN["Sentry (PII-scrubbed)"]
```

| Component | Choice | Why |
|---|---|---|
| Frontend | **Vercel Pro**, functions in `bom1` (Mumbai) | Best Next.js developer experience and preview deployments. **The Hobby plan is for personal, non-commercial use only** [Verified], so a commercial product needs Pro. No personal data is stored there |
| API + worker | **Cloud Run** in `asia-south1` | Containers without managing servers. The API scales by requests (min 1 instance avoids cold starts). The worker runs as 1 always-on instance for the Postgres queue |
| Database | **Cloud SQL for PostgreSQL**, `asia-south1`, small instance with automated backups + PITR. Add HA when revenue or SLA justifies it | Managed, India region [Verified] |
| Storage, keys, secrets | Cloud Storage, Cloud KMS, Secret Manager (Mumbai; confirm regional availability at setup) | Envelope encryption and data residency |
| Logs | Cloud Logging bucket in `asia-south1`, 400-day retention | Covers DPDP 1-year and CERT-In 180-day India logging (Section 18.9) |
| Cost | [Assumption] Order of tens to low hundreds of US dollars per month at MVP scale, dominated by the database instance, the always-on worker and Vercel Pro. Check the vendors' pricing calculators before committing | n/a |

**Alternatives considered**

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| **DigitalOcean BLR1** (App Platform + Managed PostgreSQL + Spaces, all available in Bangalore [Verified]) | Simplest and cheapest. One vendor. India region | No managed KMS (the master key goes in secrets). Fewer IAM controls. You'd arrange log retention yourself | Good fallback if GCP feels heavy |
| **AWS Mumbai/Hyderabad** (ECS Fargate + RDS + S3 + KMS) | Most complete platform. Hyderabad gives in-country DR | More operations work. App Runner is closed to new customers [Verified] | Choose if the team already knows AWS |
| **Supabase (Mumbai)** for Postgres + Auth + Storage | Fast setup. Auth included | Auto-generated Data API must be disabled or fully protected with RLS. The backend still needs a host | Viable for Postgres + Auth. Keep FastAPI as the only API |
| Neon, Render, Railway | Easy developer experience | **No India region** [Verified] | Not chosen (latency, residency) |
| Fly.io | Global | Mumbai region status unclear in current docs [Verified, partially] | Not chosen |

### 21.6 Background processing

| Job | Trigger | Owner module |
|---|---|---|
| Source change check | Periodic (per `check_interval_hours`) | ingestion |
| AI extraction | On request | ingestion |
| Reward reminder | Daily: predictions with `expected_post_by + 2 days` = today, consent REWARD_REMINDERS | verification |
| Overdue flagging + re-reconcile | Daily | verification |
| Cap re-allocation after back-dated insert | On insert | transactions |
| Portfolio snapshot + advisor run | Monthly per active user, or on material change | portfolio / advisor |
| Anonymous scenario purge (24 h), unlinked trace pruning (90 d), asserted-offer expiry | Daily | optimizer / merchants |
| Account deletion, retention purge | On request / daily | identity |
| Audit-chain verification, KB nightly export | Nightly | admin / knowledge |

All jobs are idempotent and keyed by entity + version. Retries use exponential backoff, and failed jobs alert after their final retry. Queue depth and job age are monitored.

### 21.7 Logging, monitoring and error reporting

- **Logs:** JSON via structlog, carrying `request_id`, `user_id` (pseudonymous UUID), route, status and latency. **Never** request bodies, amounts, emails, notes or tokens. A redaction filter is enforced by a unit test. Stored in the Mumbai log bucket for 400 days.
- **Metrics and alerts:**

| Signal | Alert |
|---|---|
| API error rate | > 1% for 5 min |
| Optimizer latency | p95 > 500 ms |
| Job failures, queue age | Any final failure. Age > 15 min |
| Stale rule versions held by users | Any > 90 days |
| Narration guard failure rate | > 2% (auto-disables the feature) |
| Audit-chain verification | Failure |
| Deletion requests in progress | > 24 h |
| Publications | Every publish (informational) |
| Database | CPU, connections, storage, replication lag (if HA) |

- **Errors:** Sentry with `send_default_pii=False`, scrubbing rules, and release tagging by git SHA.
- **Uptime:** external checks on `/health` and the web app.
- **Product health dashboard** (no personal data): share of recommendations by confidence, verification-entry rate, reconciliation status distribution, and the most common cause codes per card. These directly measure the product hypothesis.

### 21.8 Database backups

See Section 18.15: PITR (14 days), daily encrypted logical dumps with object lock (35 days), quarterly restore drills, and a nightly signed knowledge-base export.

### 21.9 CI/CD with GitHub Actions

```yaml
# .github/workflows/ci.yml (abridged)
on: [pull_request]
jobs:
  backend:
    runs-on: ubuntu-latest
    services:
      postgres: { image: postgres:17, env: { POSTGRES_PASSWORD: ci }, ports: ["5432:5432"] }
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv sync --frozen
      - run: uv run ruff check . && uv run ruff format --check . && uv run mypy src
      - run: uv run lint-imports                      # architecture contracts
      - run: uv run alembic upgrade head && uv run alembic check
      - run: uv run pytest -m "unit or property or golden" --cov=cardmetric.engines --cov-fail-under=95
      - run: uv run pytest -m "integration or api or security"
      - run: uv run schemathesis run --checks all http://localhost:8000/openapi.json   # against app started in CI
      - run: uv run pip-audit
  frontend:
    steps:
      - run: pnpm install --frozen-lockfile
      - run: pnpm --filter api-client generate && git diff --exit-code   # OpenAPI drift check
      - run: pnpm lint && pnpm typecheck && pnpm test
  secrets:
    steps: [ { uses: gitleaks/gitleaks-action@v2 } ]
```

| Workflow | Trigger | Steps |
|---|---|---|
| `ci.yml` | Every PR | As above + container build + image scan |
| `deploy-staging.yml` | Merge to `main` | Build once → push to Artifact Registry by **digest** → run the `migrate` job → deploy the `api` and `worker` revisions → smoke tests → Playwright E2E against staging |
| `deploy-prod.yml` | Manual (GitHub Environment with required reviewer) | Promote the **same digest** → `migrate` (expand-only) → deploy a new revision at 10% traffic → watch error rate and p95 for 10 min → 100%. Vercel promotes the matching frontend |
| `nightly.yml` | Schedule | ZAP baseline, dependency audit, reproducibility sample, restore check (weekly), AI eval (when prompts changed) |

Authentication from GitHub to GCP uses **Workload Identity Federation (OIDC)**. No service-account keys are stored in GitHub.

### 21.10 Deployment and rollback strategy

| What failed | Rollback |
|---|---|
| Backend code | Route Cloud Run traffic back to the previous revision (seconds). Safe because migrations are expand-only per release (Section 9.15) |
| Frontend | Vercel instant rollback to the previous deployment |
| Migration | Forward-fix with a new migration. Destructive (contract) steps ship one release after the code stops using the old structure |
| Bad rule publication | **Not** a database restore: publish a correction (supersede) through the normal workflow. Predictions made in the meantime keep their record, and reconciliation shows the correction |
| Data corruption | PITR into a new instance, verify, switch over (RTO ≤ 4 h) |
| Engine semantic bug | Feature-flag the affected calculation (show "temporarily unavailable" for the affected card/rule type), hotfix, bump `engine_version`, re-run affected open predictions as new rows |

### 21.11 Scaling path

| Stage | Trigger | Change |
|---|---|---|
| MVP | Up to ~10k users | 1 API instance (autoscale to a few), 1 worker, small DB |
| Growth | ~100k users | Larger DB instance + HA. More API instances. Postgres-backed rate limits. Separate worker pools (ingestion vs user jobs) |
| Scale | ~1M users | Read replica for portfolio/advisor reads. Partition `calculation_traces` and `purchase_results` by month. Move traces of unlinked scenarios to object storage (they are the largest growth driver: ~10M optimizations/month × ~15 KB ≈ 150 GB/month [Assumption]). Consider Redis for shared rate limits/hot caches. Extract the ingestion/AI worker. In-country DR in `asia-south2` (Delhi) |
| Beyond | Sustained CPU on the engine | Extract the optimizer engine as a stateless service, or optimise hot paths. The pure-function design makes both straightforward |

Throughput is not the hard problem: 10M optimizations a month averages about 4 requests per second. **Storage growth of traces and the operational load of keeping rules fresh** are what need planning.
