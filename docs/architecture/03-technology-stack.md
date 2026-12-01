# Part 3: Technology Stack

Covers section 8. Verified facts about vendors and libraries are cited in [appendix-sources.md](appendix-sources.md) §B.

---

## 8. Technology Stack

### 8.1 Verdict on the proposed stack

| Proposal | Verdict | Reason |
|---|---|---|
| Next.js + React + TypeScript + Tailwind | **Keep** | Matches your experience. Strong ecosystem. App Router gives server-rendered public pages (card catalogue) and client-heavy app pages |
| Component library | **shadcn/ui (Radix primitives + Tailwind)** | Accessible primitives, code copied into the repo (no runtime lock-in), fits Tailwind |
| Python + FastAPI + Pydantic | **Keep, with one condition** | Python's `decimal` is excellent for money. Pydantic v2 is fast, strict validation. The PDF/AI ecosystem is best in Python. **Condition:** generate the TypeScript API client from FastAPI's OpenAPI schema, so the two type systems can't drift |
| SQLAlchemy + Alembic | **Keep** (SQLAlchemy 2.0 typed ORM) | Mature, explicit SQL when needed (exclusion constraints, ranges). Alembic is standard. Avoid SQLModel: we want separate DB models and API schemas |
| PostgreSQL | **Keep, as the only database** | Ranges + exclusion constraints, JSONB, `NUMERIC`, trigram search, transactional job queue. No second database is justified |
| Redis | **Drop for MVP** | Its usual jobs are covered elsewhere: the queue (Postgres), caching (immutable rule sets cached in-process), and rate limits (in-process / edge at one instance; Postgres counters when scaling). Add it only when a measured need appears (e.g. shared rate limits across many instances under load) |
| Task queue | **Postgres-backed queue (Procrastinate)** instead of Celery + Redis | Jobs commit atomically with the data that creates them. One less service. Periodic tasks built in. Actively maintained [Verified: 3.12.0, Nov 2026] |
| Object storage | **Keep** (Google Cloud Storage in the recommended deployment. S3-compatible elsewhere) | Source documents and, later, receipts. **Local development uses a filesystem adapter.** MinIO's community repository is archived and no longer maintained [Verified], so don't build on it |
| LLM API | **Keep, scoped to admin extraction in the MVP** | Section 16 |
| OCR | **Defer** | When needed, use the LLM's vision input with user confirmation. Bank PDFs usually have a text layer. Note: **PyMuPDF is AGPL-licensed.** Use `pypdf` / `pdfplumber` (permissive licences) unless you buy a commercial licence |
| Docker | **Keep** | Local parity (Postgres), reproducible backend image, Cloud Run deploys containers |
| Kubernetes, microservices, Kafka, multiple DBs, agent frameworks | **Not used** | No requirement justifies their operating cost |

**The one alternative worth considering seriously: all-TypeScript** (Next.js + a TS backend such as Hono/NestJS + Drizzle/Prisma).
- *For:* one language, shared types, simpler hiring for a JS-first founder.
- *Against:* money maths needs a decimal library everywhere (`decimal.js`), and one slip into `number` is a silent bug. Python's PDF/AI tooling is stronger. The engine's exhaustive property-based testing (Hypothesis) has no equally mature TS counterpart.
- **Decision: Python backend**, with codegen to remove the type-drift cost. The core of this product is a correctness-critical calculation engine.

### 8.2 Component by component

| Technology | Why needed | What it does | Where used | Communicates with | MVP? | Alternatives |
|---|---|---|---|---|---|---|
| **Next.js (App Router), React, TypeScript** | UI | Pages, routing, SSR for public catalogue pages | `apps/web` | Backend REST (HTTPS + JWT), IdP SDK | Yes | Remix, Vite SPA |
| **Tailwind + shadcn/ui** | Consistent, accessible UI fast | Styling + primitives (Dialog, Tabs, Combobox) | Web | n/a | Yes | Mantine, Chakra |
| **TanStack Query** | Server-state caching, retries, invalidation | Data fetching hooks | Web | Generated API client | Yes | SWR |
| **react-hook-form + zod** | Forms with validation | Optimizer, transaction and reward forms | Web | Generated zod schemas | Yes | Formik |
| **OpenAPI codegen** (`openapi-typescript` + `openapi-fetch`, or Orval) | No drift between Python and TS types | Generates the typed client from `/openapi.json` | `packages/api-client` | CI checks the generated client is up to date | Yes | Hand-written types (no) |
| **Python 3.12+ / FastAPI** | API + dependency injection + OpenAPI | HTTP layer | `backend/` | Postgres, GCS, KMS, LLM, email | Yes | Django REST Framework, Litestar |
| **Pydantic v2** | Validation, settings, engine models, DSL | Typed models (frozen in engines) | Everywhere in the backend | n/a | Yes | attrs + cattrs |
| **SQLAlchemy 2.0 + psycopg 3** | Data access | ORM + Core for explicit SQL | Repositories | Postgres | Yes | asyncpg + raw SQL |
| **Alembic** | Schema migrations | Versioned DDL | Migration job | Postgres | Yes | Atlas, sqitch |
| **PostgreSQL 17/18** (managed) | System of record + queue | Data, constraints, jobs | All | n/a | Yes | n/a. PG 18 adds native `uuidv7()` [Verified] |
| **Procrastinate** | Background jobs, schedules | Extraction, change detection, reminders, deletion, advisor runs | `worker` process | Postgres (LISTEN/NOTIFY + polling) | Yes | Dramatiq/Celery + Redis (later, if needed) |
| **Google Cloud Storage** | Documents, receipts later, backups | Private buckets, signed URLs, object lock | Ingestion, privacy | API / worker via SDK | Yes | S3, DO Spaces |
| **Cloud KMS + Secret Manager** | Envelope encryption, secrets | Wrap per-user DEKs, store secrets | Security module | API / worker | Yes | AWS KMS / Secrets Manager. HashiCorp Vault (heavier) |
| **Managed identity provider** (Identity Platform on GCP. Alternatives: Supabase Auth, Auth0, Clerk) | No password handling, MFA for admins | OIDC tokens | Web + API (JWKS) | n/a | Yes | Self-hosted Keycloak (ops cost) |
| **Anthropic Claude API (`anthropic` SDK)** | Admin rule extraction. Later narration/OCR | Structured extraction, guarded narration | `ai/` adapter in worker | HTTPS | Admin extraction in Phase 2 | Any provider behind the `LlmClient` protocol |
| **pypdf / pdfplumber** | Deterministic PDF text extraction (for quote verification) | Text + page map | Ingestion | n/a | Yes | pdfminer.six. PyMuPDF (AGPL) |
| **Transactional email** (Amazon SES in Mumbai, Postmark, or Resend) | Reward-posting reminders (consented) | Send email | Worker | HTTPS/SMTP | Phase 3 | Any provider with a DPA |
| **Sentry** (or self-hosted GlitchTip) | Error reporting | Exceptions with PII scrubbing | API, worker, web | HTTPS | Yes | Cloud Error Reporting |
| **Cloud Logging + Monitoring** | Logs (India region, 1 year), metrics, uptime | Structured JSON logs, alerts | All | n/a | Yes | Grafana stack, Better Stack |
| **Docker** | Reproducible runtime | Backend image, local Postgres | Dev, CI, deploy | n/a | Yes | Nix |
| **GitHub Actions** | CI/CD | Lint, test, build, deploy | Repo | Cloud via OIDC | Yes | n/a |
| **uv** (Python) and **pnpm** (JS) | Fast, locked dependency management | Lockfiles | Repo | n/a | Yes | Poetry. npm |
| **Testing**: pytest, Hypothesis, Schemathesis, Playwright, import-linter | Correctness, API contracts, E2E, architecture rules | Section 20 | CI | n/a | Yes | n/a. Schemathesis and import-linter are actively maintained [Verified] |

### 8.3 Final recommended stack

```text
Frontend   Next.js (App Router) · React · TypeScript · Tailwind · shadcn/ui · TanStack Query
           react-hook-form + zod · generated OpenAPI client · Vercel (Pro plan, functions in bom1/Mumbai)
Backend    Python 3.12+ · FastAPI · Pydantic v2 · SQLAlchemy 2.0 (psycopg 3) · Alembic
           Procrastinate (Postgres job queue) · pypdf/pdfplumber · cryptography · anthropic SDK
Data       PostgreSQL 17/18 (Cloud SQL, Mumbai) · Cloud Storage (Mumbai) · Cloud KMS · Secret Manager
Identity   Managed OIDC provider (Identity Platform: separate user and admin tenants, admin MFA)
Ops        Docker · Cloud Run (Mumbai: api + worker) · GitHub Actions (OIDC to GCP)
           Cloud Logging/Monitoring (India region) · Sentry (PII-scrubbed)
Not used   Redis · Kubernetes · microservices · message brokers · second database · agent frameworks
```

Why Google Cloud Mumbai: Cloud Run and Cloud SQL for PostgreSQL are both available in `asia-south1` (Mumbai) and `asia-south2` (Delhi) [Verified]. Together with KMS, Secret Manager and regional log buckets, it keeps personal data and logs in India with little operational work. Confirm KMS and Secret Manager regional availability at setup. Alternatives and trade-offs are in Section 21.
