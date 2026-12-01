# Part 17: Risks, Architectural Decisions and the Final MVP

Covers sections 23, 24 and 25.

---

## 23. Technical Risks and Mitigations

### 23.1 Risk register

| # | Risk | Likelihood | Impact | Mitigation | Early-warning signal |
|---|---|---|---|---|---|
| 1 | **Card rules wrong or stale** | High | High | Citations required. Maker-checker. Golden suites. 90-day freshness SLA with confidence downgrade. Conservative defaults. Reconciliation analyst signals | Stale-version count. `ALT_*` hypothesis matches per card |
| 2 | **Analyst bandwidth is the bottleneck** | High | High | Small catalogue first. Prioritise by holders. Clone-from tooling. Change detection. AI drafting (Phase 2+) | Review queue age. Unreviewed source changes |
| 3 | **No reliable merchant-offer feed** | High | Medium | User-asserted offers. Curated top merchants. Say "no verified offers" honestly | Share of results with offers. User-asserted offer volume |
| 4 | **Users don't enter actual rewards** (the verification hypothesis fails) | Medium | High | One-tap record from results. Reminders at the posting date. Statement-level entry. Paste-alert parsing (Phase 5). Measure from day one | Verification-entry rate (target in Section 25) |
| 5 | MCC unknowable before purchase | High | Medium | Three-valued logic. Evidence levels. Aggregated (consented) MCC reports. LOW confidence label | Share of LOW-confidence results due to MCC |
| 6 | Ambiguous issuer wording (caps, bases) | High | Medium | Recorded interpretation + `unmodelled_terms`. Alternative-interpretation hypotheses. Corrections from aggregated actuals | `ALT_CAP_INTERPRETATION` matches |
| 7 | DSL can't express new rule patterns | Medium | Medium | `rule_unmodelled_terms`. Versioned DSL with an evaluator registry | Count of unmodelled terms per card |
| 8 | Calculation bugs | Medium | High | Pure engines, property and golden tests, nightly reproducibility checks, feature flags per rule type | Reproducibility mismatches. Bug reports |
| 9 | Date and timezone boundary errors | Medium | Medium | IST business dates, explicit boundary tests (F21, H1) | Test failures |
| 10 | Floating-point creep (JS or Python) | Medium | High | Decimal strings, lint rules, generated types, no frontend arithmetic | Lint violations |
| 11 | User-data breach | Low | High | Section 18 controls, minimisation, encryption, IDOR matrix | Security alerts. ZAP findings |
| 12 | Erroneous or malicious rule publication | Low | High | MFA, maker-checker, impact report, anomaly flags, supersede-to-fix | Publish alerts. Anomaly flags |
| 13 | LLM extraction errors or prompt injection | Medium | Medium | Deterministic validators, human review, evaluation set, no tools | False-confidence rate |
| 14 | Trace storage growth | Medium | Medium | Pruning unlinked traces, partitioning, object-storage offload | DB storage growth |
| 15 | Regulatory change (DPDP rollout, CCPA e-commerce rules, RBI) | Medium | Medium | Purpose-based consent architecture, retention store, counsel review cadence (quarterly) | Regulatory watch list |
| 16 | Liability or trust damage from a wrong recommendation | Medium | High | Conservative defaults, ranges, sources, disclaimers reviewed by counsel, honest copy | Complaints. NEEDS_INVESTIGATION rate per card |
| 17 | Two-language stack overhead | Medium | Low | OpenAPI codegen, drift check, small API | Drift-check failures |
| 18 | Small-team operations load | High | Medium | Managed services, runbooks, alerts, no Redis/Kubernetes | On-call pages per week |
| 19 | Vendor lock-in | Low | Medium | Containers, standard Postgres, integration protocols | n/a |

### 23.2 Architectural weaknesses we accept knowingly

- **Predictions are only as good as recorded data** (caps, unrecorded spend). We disclose this instead of hiding it.
- **No real-time offer coverage.** Accepted until a licensed source or partnership exists.
- **One region.** Accepted for the MVP. DR to Delhi is in the scaling path.
- **In-process rate limiting and cache.** Fine for one or a few instances. Revisit when scaling out.

### 23.3 Open questions requiring legal review

| # | Question |
|---|---|
| L1 | Scope of DPDP Rule 8(3) retention after account deletion: which data goes into the retention store, for how long, and who can access it |
| L2 | Copyright and terms: storing issuer PDFs internally, and quoting short excerpts in the app |
| L3 | Automated fetching of registered issuer URLs: per-site terms review. IT Act considerations |
| L4 | Whether the app is a "platform"/"e-commerce entity" under CCPA guidelines and the E-Commerce (Amendment) Rules 2026 (from 1 Jan 2027). Self-audit duties. Review of claims copy |
| L5 | Recommendations without commissions vs any future referral/affiliate arrangement: RBI DSA/DMA implications, Digital Lending (LSP) definitions, disclosure duties |
| L6 | Adequacy of 18+ self-declaration under DPDP children's provisions |
| L7 | Cross-border processors (LLM, error tracking, email, IdP): contracts per R6, transfer conditions |
| L8 | CERT-In log location (the FAQ is inconsistent). Point-of-contact obligations |
| L9 | Applicability of RBI card-data directions to a non-payment app (we store none) |
| L10 | Terms of use, disclaimers, liability limits, grievance mechanism text |
| L11 | Use of bank and card names (nominative use). **No bank logos or card art in the MVP** unless permitted. Avoid anything that could look like impersonating an issuer |
| L12 | Standard for aggregated, consented MCC learning from user reports (de-identification threshold) |

---

## 24. Architectural Decisions and Trade-offs

| ADR | Decision | Alternatives considered | Why | Trade-off accepted | Revisit when |
|---|---|---|---|---|---|
| 01 | **Modular monolith**, one image, `api` + `worker` processes | Microservices | Small team. Transactional consistency. Simple ops | Must enforce boundaries by tooling (import-linter) | Independent scaling or team > ~15 engineers |
| 02 | **Python backend, TypeScript frontend, OpenAPI codegen** | All-TypeScript | `decimal`, Hypothesis, PDF/AI tooling | Two languages | If the engine moves into a shared runtime |
| 03 | **PostgreSQL only** (including the job queue). No Redis | Celery + Redis. Separate document store | Fewer moving parts. Atomic job enqueue | Queue throughput limits (far above MVP needs) | Shared rate limits or hot caches at scale |
| 04 | **Rules as typed data (DSL) evaluated by a pure engine** | Per-card code plugins. Generic rule engines. LLM evaluation | Auditable, diffable, versionable, testable. Analysts can edit it | Some terms don't fit (handled by `unmodelled_terms`) | Recurring unmodelled patterns → DSL v2 |
| 05 | **Bitemporal immutable rule versions** | Mutable rows + audit log | Historical accuracy, reproducibility, correction vs change separated | More rows. Some query complexity | n/a |
| 06 | **A rule version is a complete snapshot** (including redemption options) | Shared program-level tables | One unit to verify and cite | Duplication across cards of one program | n/a |
| 07 | **Three-valued logic + expected/worst/best** | A single estimate. A probabilistic model | Honest without inventing probabilities | Wider ranges to explain in the UI | When reliable probabilities exist (e.g. MCC evidence counts) |
| 08 | **Options = card × payment mode × compatible offer set. Default not stackable** | Greedy "best offer" | Transparent. Never assumes unverified stacking | More options to present (pruned) | n/a |
| 09 | **Three rankings, no single savings figure** | A single "best card" score | Different user goals. CCPA-aligned honesty | Slightly more complex UI | n/a |
| 10 | **Immutable predictions. Reconcile against transaction-date rules. Hypotheses = engine re-runs** | Recompute everything on view | Verifiable history, explainable differences | Storage | n/a |
| 11 | **Six statuses. Never claim a bank error** | Binary match/mismatch | Avoids false accusations. Asks for facts | Users sometimes get "insufficient information" | n/a |
| 12 | **AI only for admin extraction (MVP). Human maker-checker. Template explanations** | LLM in the user path. Auto-publish | Correctness, privacy, cost | Less fluent explanations initially | Phase 2–3 narration under the guard |
| 13 | **User-asserted offers instead of scraping merchants** | Scraping. Affiliate APIs | Legal/terms risk. Neutrality | Coverage depends on users and analysts | Licensed data source or partnership |
| 14 | **No card numbers, not even the last four digits** | Store last four for UX | Minimisation, trust | Users distinguish cards by nickname | n/a |
| 15 | **Managed IdP. Email OTP/Google sign-in. No SMS** | Own auth. SMS OTP | Security, no DLT overhead | IdP dependency | If phone login is needed (DLT registration) |
| 16 | **India-region hosting (GCP Mumbai) + Vercel Pro** | DigitalOcean BLR1. AWS Mumbai. Non-India PaaS | Residency, KMS, regional logs | GCP learning curve | Cost or team familiarity |
| 17 | **Decimal strings in JSON. No money arithmetic in the frontend** | JSON numbers | Correctness | Formatting code | n/a |
| 18 | **Anonymous comparisons allowed** (24 h, rate-limited) | Login required | Lower friction, privacy-first | Abuse surface (rate limits) | If abuse appears |
| 19 | **Envelope encryption + crypto-shredding + retention store** | Disk encryption only | Real deletion even in backups, while meeting retention | Key-management complexity | n/a |
| 20 | **Hash-chained, append-only audit log** | Plain audit table | Tamper evidence for knowledge changes | Verification job | n/a |

---

## 25. Final Recommended MVP

### 25.1 Definition

> A private-beta web app where an Indian credit-card holder enters a purchase, sees which of their cards gives the lowest payable amount, the highest rewards and the lowest effective cost, with every number sourced and every uncertainty stated. They then record the purchase, enter what their bank credited, and get an honest verdict on whether the rewards match the card's published terms.

### 25.2 Scope

| In | Out (later) |
|---|---|
| 10 cards from 3 issuers at beta start, growing to 25 by public launch. Each card with a published, cited, maker-checked rule version and ≥ 8 golden scenarios | EMI comparisons (after the first iteration), Travel profile transfer estimates |
| About 10 merchants with channels and MCC evidence. Verified offers for 3 merchants. User-asserted offers | Merchant scraping, price lookups, affiliate APIs |
| Optimizer: full payment, three rankings, expected/worst/best, decision-critical questions, traces, sources, freshness, CONSERVATIVE + PRACTICAL valuation | AI narration |
| Record purchase (one tap or manual), refunds, per-transaction actual rewards, reconciliation with six statuses, questions, bank query template, reminders (consented) | Statement-level entry (first post-beta increment), OCR, paste-alert parsing |
| Registration with a per-purpose consent ledger, export, deletion with retention store, grievance contact | Consent Manager integration |
| Admin: source registry, citations with quote verification, structured rule editor, maker-checker publish, offer editor, golden runner, audit log | AI extraction assist (Phase 2 end) |
| GCP Mumbai + Vercel Pro, CI/CD, monitoring, backups, incident runbook | HA database, DR region, Redis |

### 25.3 Success metrics for the beta ([Assumption] targets to calibrate)

| Metric | Target | Why it matters |
|---|---|---|
| **Verification-entry rate**: recorded purchases with actual rewards entered within 60 days | ≥ 30% | Tests the main product hypothesis |
| Explainability: entered actuals ending MATCHED or EXPLAINED | ≥ 80% | Tests the rules and engine quality |
| Recommendation confidence: HIGH or MEDIUM | ≥ 70% | Tests data coverage |
| Rule freshness: MVP cards verified within 90 days | 100% | Trust |
| Published rows without a citation | 0 | Non-negotiable |
| Decision-critical questions answered | ≥ 60% | UX of uncertainty |
| P1 security or privacy incidents | 0 | Non-negotiable |

**Pivot signal:** if verification entry stays below ~10% after 3 months despite reminders and one-tap entry, verification probably needs automated ingestion to work. In that case, prioritise paste-alert parsing and statement-level entry, and re-examine the optional integrations in Section 18.13 before building more personalisation.

### 25.4 The first two weeks of building

1. Repo, CI and Docker. GCP project in Mumbai. Cloud SQL. The IdP tenants.
2. Alembic baseline for the knowledge-base tables **with the immutability triggers and exclusion constraint**, plus their integration tests (H2, H3). This is the foundation everything else trusts.
3. The rules DSL v1 Pydantic models and three-valued condition evaluators, with unit tests. Golden scenarios F1–F7 written by the analyst from the official documents.
4. Admin: upload a source → create a citation (quote verified) → draft one card version by hand.

When those four work together, the core idea is already provable on one card. Everything after that is breadth.

### 25.5 Beta launch checklist

- [ ] Counsel sign-off on the privacy notice, terms, disclaimers and claims copy (L1, L4, L6, L10, L11).
- [ ] DPDP: consent ledger, withdrawal, export, deletion + retention store, grievance contact, breach runbook.
- [ ] CERT-In point of contact named. 6-hour reporting rehearsed. India-region logs retained for 400 days.
- [ ] All beta cards: cited, maker-checked, golden-tested, verified within 90 days.
- [ ] IDOR and role matrices green. ZAP baseline clean. Restore drill done.
- [ ] Product-health dashboard live (confidence mix, verification-entry rate, reconciliation outcomes).
- [ ] Copy review: no "you save", no urgency, sources and dates visible, "estimates, final rewards determined by your bank".
