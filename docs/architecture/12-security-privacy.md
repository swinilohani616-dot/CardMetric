# Part 12: Security, Privacy and Regulatory Architecture

Covers section 18. Labels: **[Verified]** means checked against a primary source on or around 1 December 2026 (citations in [appendix-sources.md](appendix-sources.md) §A). **[Legal requirement]** marks what a verified source requires. **[Engineering]** marks our design choice. **[Legal review]** marks questions a qualified Indian lawyer must answer before launch. Nothing here is legal advice.

---

## 18. Security and Privacy Architecture

### 18.1 Data inventory and classification

| Class | Examples | Sensitivity | Where stored | Protection |
|---|---|---|---|---|
| Identity | email, IdP subject, display name | Personal | IdP + `users` | Disk encryption, access control |
| Card holdings | which card products, nickname, statement day | Personal (financial profile) | `user_cards` | Same. **No card numbers, no last four digits** |
| Purchases and rewards | merchant, amount, date, rewards credited | Personal (financial) | `user_transactions`, `actual_rewards`, ... | Same, plus field-level encryption for free-text notes |
| User facts and spend profile | Prime membership, monthly category spend | Personal | `user_facts`, `spend_profiles` | Same |
| Receipts (Phase 5) | images, extracted fields | Personal, may contain more than needed | Object storage (private) | Envelope-encrypted with the user's key. Deleted after extraction by default |
| Consent ledger | purposes, notice version, timestamps | Personal, compliance evidence | `user_consents` | Append-only |
| Knowledge base | rules, offers, sources | Non-personal | DB + object storage | Integrity controls (maker-checker, audit) |
| Logs | request logs, audit logs | May contain pseudonymous IDs and IP hashes | India-region log storage | No request bodies, no amounts or emails in logs |
| Anonymous scenarios | amount, merchant, cards chosen, session hash | Low (no identity) | `purchase_scenarios` | Purged after 24 hours |

**Never collected [Engineering, matches regulation]:** full card numbers, the last four digits, expiry, CVV, OTPs, UPI PINs, net-banking credentials, bank passwords, PAN/Aadhaar.

RBI's Card-based Transaction Directions (27 Nov 2026) allow entities other than issuers and networks to store only "last four digits of actual card number and card issuer's name" for tracking or reconciliation [Verified]. We need neither, so we store neither.

Free-text fields are scanned for 12–19-digit sequences that pass a Luhn check, and rejected: "Please don't enter card numbers. We never need them."

### 18.2 Authentication [Engineering]

| Aspect | Design |
|---|---|
| Provider | Managed OIDC identity provider. No passwords stored by us. On the recommended Google Cloud stack: Identity Platform (separate tenants for users and admins). Alternatives: Supabase Auth, Auth0, Clerk. Choose on admin MFA support, data location, cost and SDK quality |
| User sign-in | Email one-time code or magic link, plus Google Sign-In using identity scopes only (`openid email profile`; Google lists sign-in scopes as non-sensitive [Verified, partially]). **No SMS OTP in the MVP**: commercial SMS in India requires TRAI DLT registration of the sender and templates, plus URL/callback whitelisting [Verified] |
| Tokens | Short-lived access JWT (≤ 15 min). Refresh handled by the IdP SDK. The API verifies signature, `iss`, `aud`, `exp` and `nbf` against cached JWKS |
| Token storage | MVP: IdP SDK in the browser with a strict CSP (18.7). Hardening option: a Next.js backend-for-frontend with httpOnly, SameSite=Strict cookies |
| Admin sign-in | Separate tenant/audience. **MFA required** (WebAuthn or TOTP), checked via the `amr` claim. 8-hour session. Step-up re-authentication for publish, role changes and support access |
| Account recovery | Through the IdP's email flow only |

### 18.3 Authorization and user-data isolation [Engineering]

1. **Ownership in repositories.** Every user-table query is built from `UserScopedRepository(user_id)`. There is no unscoped `get(id)` for user tables. A missing or foreign row returns **404** (not 403), so existence isn't revealed.
2. **Admin RBAC.** EDITOR / REVIEWER / PUBLISHER / SUPPORT / SUPERADMIN, plus maker-checker. **Admin roles grant no access to user financial data.**
3. **Support access** ("break glass"): requires a ticket reference and the user's in-app consent for that session. It is time-boxed (2 hours), read-only and audit-logged, and the user is notified.
4. **Defence in depth (Phase 2):** PostgreSQL Row-Level Security on user tables using `SET LOCAL app.user_id`, as a second wall behind the repositories.
5. **Automated IDOR tests:** for every endpoint with a path id, a test creates resources as user A and asserts 404 for user B (Section 20).

### 18.4 Encryption

| Layer | Design |
|---|---|
| In transit | TLS 1.2+ everywhere (1.3 preferred). HSTS with preload on the web domain. TLS required on DB connections (`sslmode=verify-full`). Private networking between services and the database |
| At rest (storage) | Provider-managed encryption for the database, backups and object storage (on by default on major clouds) |
| Field level | **Envelope encryption**: each user has a data key (DEK), stored wrapped by a KMS key-encryption key in `users.wrapped_data_key`. It encrypts free-text notes, receipt files and any future high-sensitivity fields. Done with AES-GCM via the `cryptography` library |
| Crypto-shredding | On account deletion, destroying the wrapped DEK makes any copies of encrypted fields (including in backups) unreadable |
| Key management | Cloud KMS. KEK rotation yearly (rewrap DEKs lazily). Separate keys per environment. A separate **retention KEK** for the statutory retention store (18.11) |

Amounts and dates are *not* field-encrypted: the engine needs to query them (cap periods, aggregates). They are protected by access control, private networking and disk encryption.

### 18.5 Secrets management [Engineering]

- Secrets live in the cloud Secret Manager and are injected at runtime. They never go in the repo, Docker images or CI logs.
- `gitleaks` runs in pre-commit and CI.
- Separate secrets per environment. Rotation every 90 days for the DB password, LLM key and email key, or on any personnel change.
- CI deploys use workload identity federation (OIDC from GitHub Actions to the cloud), so no long-lived cloud keys are stored in GitHub.

### 18.6 Database security [Engineering]

| Role | Rights |
|---|---|
| `migrator` | DDL. Used only by the migration job |
| `app_rw` | DML on application tables. **No UPDATE/DELETE** on `audit_logs`, `calculation_traces` or published knowledge (enforced by grants + triggers) |
| `app_privacy` | DELETE on user tables and traces. Used only by the deletion worker |
| `readonly_ops` | Read on knowledge and operational tables, **not** user tables. For dashboards |

- No public IP. Access through the private network and the cloud's IAM-authenticated proxy.
- Human access to production goes through a just-in-time grant and is audited.
- `statement_timeout` (5 s for the API, longer for workers), connection pooling, and `pgaudit`-style logging of DDL and privileged roles.

### 18.7 API protection [Engineering]

| Control | Design |
|---|---|
| Rate limiting | Per principal and per IP token buckets. Anonymous optimizer: 20/hour/IP. Authenticated: 120 optimizations/hour/user. Writes: 300/hour/user. Admin: 600/hour. MVP: in-process limiter (single instance) plus the cloud edge (WAF/DDoS). When running more than one instance: Postgres-backed counters, or Redis if they become hot |
| Input validation | Pydantic strict models: max lengths, decimal bounds (amount ₹1 to ₹1 crore), enumerations, `extra="forbid"`. Card-number detection on free text. URL inputs are parsed for the domain only and **never fetched** in the MVP |
| Output | No stack traces. RFC 9457 problem details. Decimals as strings |
| Browser security | CSP (`default-src 'self'`, no inline scripts except hashed, `connect-src` = API + IdP), `X-Content-Type-Options`, `Referrer-Policy: strict-origin-when-cross-origin`, `frame-ancestors 'none'` |
| CORS | Allow only the web app origins |
| CSRF | Bearer tokens are not sent automatically by browsers. With the BFF cookie option, use SameSite=Strict + CSRF token |
| Idempotency | `Idempotency-Key` required on `POST /transactions` and `/actual-rewards` |

### 18.8 File-upload validation [Engineering]

Applies to admin documents (MVP) and receipts (Phase 5).
- Size limits: documents 30 MB / 300 pages, images 10 MB.
- Type checked by **magic bytes**, not extension. Allowlist: PDF, PNG, JPEG, HEIC (converted to JPEG).
- PDFs: reject encrypted files, embedded JavaScript and embedded files. Parse in the worker with time and memory limits.
- Images: decode and **re-encode** (strips EXIF/GPS and polyglots). Reject huge dimensions (decompression bombs).
- Malware scan (ClamAV in the worker image) before the file is processed.
- Stored in a private bucket under random keys, served only through short-lived signed URLs from a separate domain. Never rendered inline on the app domain.

### 18.9 Audit logs [Engineering + Legal requirement]

- **Logged:** admin actions (every knowledge change with a field diff), publications, role changes, support access, consent changes, export/deletion requests and completion, authentication anomalies (from the IdP), and changes to security configuration.
- **Integrity:** append-only, hash-chained rows, verified nightly. The app role cannot update or delete them.
- **Retention:** at least **1 year** for logs relating to personal-data processing (DPDP Rules R6(1)(e) and R8(3), effective about 13 May 2027 [Verified, date computed from "18 months after publication"]). At least **180 days within Indian jurisdiction** for ICT system logs under the CERT-In Directions (2022) [Verified. The CERT-In FAQ is internally inconsistent on whether copies may be kept abroad: [Legal review]]. Our design keeps all logs in the India region for 1 year. Knowledge-change audit (non-personal) is kept indefinitely.
- **Time sync:** NTP-synchronised clocks with the time zone recorded (CERT-In FAQ accepts cloud-native time services) [Verified].

### 18.10 Consent management [Legal requirement + Engineering]

DPDP Act 2023 + DPDP Rules 2025 (G.S.R. 846(E), gazetted 13 Nov 2025). Rule 3 (notice) and most other obligations apply from about 13 May 2027. Rule 4 (Consent Managers) from about 13 Nov 2026 [Verified. Dates computed from the Rules' "one year / eighteen months after publication"]. **We design for full compliance from launch.**

| Requirement (source) | Architecture |
|---|---|
| Notice must stand alone, in clear and plain language, with an itemised list of personal data, specific purposes, and how to withdraw consent, exercise rights and complain to the Board (R3) [Verified] | A versioned privacy notice (`notice_version`), shown before account creation, with a per-purpose list matching `user_consents.purpose`. Plain-language summary plus full text |
| Withdrawal as easy as giving consent (R3, s.6(4)) [Verified] | Settings → Privacy: one toggle per purpose, the same number of clicks as granting it. Withdrawal takes effect immediately (jobs check consent at run time) |
| Purpose limitation [Legal requirement] | Each processing job declares its purpose and checks consent: reminders need REWARD_REMINDERS, narration needs AI_NARRATION, MCC learning needs AGGREGATE_MCC_LEARNING |
| Consent Managers (R4, s.6(7)–(9)) | [Future] Interface to accept consent artefacts from registered Consent Managers once they operate. Our ledger model can store such references |
| Rights requests and grievances within 90 days (R14); publish contact details of a DPO or responsible person (R9) [Verified] | `data_subject_requests`. Self-service export (JSON) and deletion. Correction through normal editing. Grievance form. **Internal SLA: 15 days** (well within 90). Contact published in the app and notice |
| Children: verifiable parental consent for under-18s; no tracking or targeted ads aimed at children (s.9, R10) [Verified] | **Product is 18+ only.** Age declaration at signup, plus terms. Credit-card holders are generally adults, so we do not process children's data knowingly. [Legal review: whether self-declaration is sufficient] |

### 18.11 Data retention and deletion [Legal requirement + Engineering]

**The tension to design around:** users expect "delete my account" to erase their data. But DPDP Rules R8(3) require a Data Fiduciary to retain "such personal data, associated traffic data and other logs" for at least one year from processing. The Rules' own illustration applies this even after the user deletes their account [Verified, effective ~13 May 2027]. **The exact scope of what must be retained needs legal review.** The architecture supports any answer:

```mermaid
flowchart TD
    A["User requests deletion (or consent for CORE_SERVICE withdrawn)"] --> B["Confirm + 7-day undo window (configurable; [Legal review])"]
    B --> C["Deletion job (app_privacy role)"]
    C --> D["Build minimal retention record per legal policy: identifiers, consent ledger, access/processing logs, and any personal data counsel says R8(3) covers"]
    D --> E["Encrypt with RETENTION KEK; write to retention store (India region, separate bucket, object lock, access only via break-glass legal process); expiry = last processing + 1 year"]
    C --> F["Hard-delete user rows in dependency order; delete objects (receipts)"]
    F --> G["Destroy wrapped DEK = crypto-shred encrypted fields everywhere incl. backups"]
    G --> H["Delete IdP account"]
    H --> I["Write audit entry; confirm to user with what was deleted and what is retained, why, and until when"]
    E --> J["Daily purge job deletes expired retention records"]
```

| Data | Active retention | After deletion |
|---|---|---|
| Account, cards, transactions, predictions, reconciliations, traces | While the account is active | Hard-deleted from live tables. Retention record per legal policy (≤ 1 year), then purged |
| Anonymous scenarios | 24 hours | n/a |
| Signed-in optimization history | Results kept 12 months. Full traces of scenarios **not** linked to a recorded purchase pruned after 90 days (summary kept). Traces linked to a transaction live as long as the transaction | Deleted with the account |
| User-asserted offers | Until offer expiry + 30 days | Deleted with the account |
| Receipts (Phase 5) | Deleted right after extraction (default) | n/a |
| Application logs | 1 year (DPDP) and ≥ 180 days in India (CERT-In) | Pseudonymous. Expire on schedule |
| Backups (PITR + dumps) | 35 days | Expire. Encrypted fields already shredded |
| Inactive accounts | [Engineering] Remind after 18 months of inactivity, propose deletion after 24 months. (The Third Schedule's 3-year inactivity erasure applies only to large e-commerce, gaming and social-media platforms [Verified], but minimisation is a good principle anyway) | |

### 18.12 Regulatory map

| Instrument | Applies to us? | Obligations / constraints | Architecture response | Status |
|---|---|---|---|---|
| **DPDP Act 2023 + Rules 2025** | **Yes** (Data Fiduciary for users' personal data) | Notice, consent, withdrawal, security safeguards (encryption, access control, logs, backups, processor contracts: R6), breach notice to users "without delay" and to the Board "without delay" + detailed report within **72 hours** (R7), retention (R8), rights within 90 days (R14), children (R10). Penalties up to ₹250 crore (security safeguards) | 18.4–18.11, 18.16 | [Verified]. Exact retention scope: [Legal review] |
| IT Act s.43A + SPDI Rules 2011 | Yes until DPDP s.44(2) commences (~May 2027) | "Reasonable security practices" for sensitive personal data, including financial information | Same controls. Privacy policy also meets SPDI until then | [Verified, partially] commencement split from secondary sources |
| **CERT-In Directions (28 Apr 2022)** | **Yes** (body corporate) | Report listed incidents **within 6 hours** of noticing. Point of contact. Logs 180 days (Indian jurisdiction). NTP sync | Incident runbook (18.16), India-region logs, named PoC | [Verified] |
| RBI Card-based Transaction Directions (27 Nov 2026) | Primarily payment-chain entities | Only issuers/networks store card data for card-not-present payments. Others may store last four digits + issuer name for reconciliation | We store neither | [Verified]. Applicability to non-payment apps: [Legal review] |
| RBI Credit/Debit Card Directions 2025 (28 Nov 2025) | Issuers (and, through them, their DSAs/DMAs) | Reward-programme transparency on issuer websites (¶72). DSA/DMA conduct (¶11, ¶41, ¶44) | Official issuer pages as primary sources. **No paid solicitation in the MVP**, so we are not acting as an issuer's agent | [Verified]. If referral fees are ever accepted: [Legal review] |
| RBI Storage of Payment System Data (2018) | Payment system operators and banks | Payment data stored only in India | We are not a payment system operator. We host in India anyway | [Verified] scope. [Legal review] for confirmation |
| RBI Account Aggregator Directions 2025 | Not directly | FIUs must be regulated by a financial-sector regulator. Unregulated firms can only be technology providers to FIUs. Credit cards are not among listed FI types | AA not feasible for us now (18.13) | [Verified]. ReBIT schema status not verified |
| NPCI RuPay credit card on UPI | Rules for issuers/networks | Rewards via UPI "shall not be lower" than RuPay card transactions (with an exception where no interchange) | `RAIL_IN` condition. Never assume lower UPI rewards without an issuer source | [Verified] |
| **CCPA Dark Patterns Guidelines 2023; Misleading Ads Guidelines 2022** | Very likely (a platform offering services in India) | No interface interference, false urgency, bait-and-switch, disguised ads. Claims must be substantiated, with **source and date**. Disclaimers prominent. Material connections disclosed | Source + "verified on" badges. Three separate rankings, no single "savings" claim. No urgency patterns. Any commercial relationship disclosed. No sponsored placement | [Verified]. Annual self-audit recommended |
| Consumer Protection (E-Commerce) Amendment Rules 2026 (from 1 Jan 2027) | Unclear: are we an "e-commerce entity"? | Dark-pattern compliance, annual self-audit, sponsored-listing disclosure | Same controls | [Verified press release only]. [Legal review] |
| TRAI TCCCPR (DLT) | Only if we send SMS | Sender/template registration, URL/callback whitelisting | No SMS in the MVP | [Verified, partially] |
| Google API Services User Data Policy / restricted scopes | Only if Gmail integration is built | Restricted scopes need verification and an annual CASA assessment (we pay the assessor), Limited Use, permitted app types | Deferred (18.13) | [Verified] |
| Google Play SMS policy | Only for an Android app reading SMS | READ_SMS is limited to default handlers. Temporary exceptions include "SMS-based money management" via declaration | Deferred. Prefer user-pasted alert text | [Verified] |
| Merchant website terms (e.g. Amazon.in Conditions of Use) | Yes if we touched their sites | Prohibit robots / data mining / collection of listings and prices | No merchant scraping (Section 17) | [Verified] |

### 18.13 Integration feasibility

| Integration | Ordinary startup can do it? | What it needs | Verdict |
|---|---|---|---|
| Manual entry (MVP) | Yes | DPDP compliance | **MVP** |
| Paste an alert SMS/email text into the app | Yes | Consent, parsing on the server, no storage of raw text after parsing | Phase 5 (cheap, private) |
| User forwards bank-alert emails to a personal inbound address | Yes (no Gmail API) | Inbound email processor, per-user address, consent, strict parsing, deletion | Phase 5+ option |
| Gmail API (`gmail.readonly` / `gmail.metadata`) | Technically yes, but heavy | Restricted scopes: brand + data-access verification, **annual third-party CASA assessment** (developer pays the assessor), Limited Use (which also bars using the data for credit-worthiness or lending), and a fit within Google's permitted app categories (current text names reporting/monitoring such as travel or package tracking, not expense tracking explicitly) [Verified] | Defer. Only with proven demand. [Legal review] + Google policy review |
| Android SMS reading | Only as an Android app | Play's SMS permission policy: default-handler or approved exception ("SMS-based money management") with a Permissions Declaration [Verified] | Defer |
| User-selected statement PDF upload | Yes | High-sensitivity handling, never store PDF passwords, extract-and-delete, consent | Phase 5, careful |
| Receipt OCR | Yes | Consent, deletion, user confirmation | Phase 5 |
| Account Aggregator | **No** (not as FIU) | Must be a regulated entity. Credit-card data isn't a listed FI type [Verified] | Not feasible now. Revisit only through a regulated partner and if card data becomes available |
| Bank APIs | Partnership only | Agreements, approvals. Portals are partner-oriented [Verified for HDFC] | Business-development track |
| Card-network data (offers, MCC lookup) | Unknown | Network partner programmes (not verified) | Investigate later |
| Affiliate APIs (Amazon Creators API) | Yes, with eligibility (10 qualifying sales in 30 days) [Verified] | Affiliate relationship → CCPA material-connection disclosure, neutrality governance | Not MVP |
| Issuer referral commissions | Business agreement | DSA/DMA implications under RBI card directions. CCPA disclosure | Avoid in MVP. [Legal review] before any deal |

### 18.14 Threat model (most important risks)

| # | Threat | Impact | Main mitigations |
|---|---|---|---|
| T1 | Broken object-level authorisation (one user reads another's purchases) | Privacy breach | User-scoped repositories, 404 on mismatch, IDOR test matrix, RLS (Phase 2) |
| T2 | User account takeover | Exposure of the financial profile | Managed IdP, OTP throttling, session revocation, new-device notice, no high-value actions possible (no money movement) |
| T3 | Admin compromise → malicious or erroneous rule publication | Wrong recommendations at scale | MFA, maker-checker, step-up for publish, anomaly checks (rate change > 2× or new exclusion flagged), golden-scenario gate, alert on every publish, rollback by supersession |
| T4 | Insider access to user data | Privacy breach | No admin UI for user data, break-glass with consent and audit, JIT database access |
| T5 | Database or backup exposure | Mass breach | Private networking, encryption, least-privilege roles, crypto-shredding, encrypted backups in a separate project |
| T6 | Prompt injection through documents | Bad drafts | Section 16.9 (schema, quote verification, human review) |
| T7 | XSS / token theft | Session hijack | React escaping, strict CSP, no `dangerouslySetInnerHTML`, AI text rendered as plain text |
| T8 | SSRF through URL fields or source fetcher | Internal network access | MVP never fetches user URLs. Fetcher uses an allowlist, blocks private IP ranges, no cross-domain redirects |
| T9 | Optimizer abuse / scraping of the catalogue / DoS | Cost, availability | Rate limits, WAF, cached public catalogue, anonymous limits |
| T10 | Supply-chain compromise | Code execution | Lockfiles, Renovate/Dependabot, `pip-audit`/`npm audit`, pinned digests for base images, SBOM, protected branches, required reviews |
| T11 | Secrets leak | Account compromise | Secret Manager, gitleaks, OIDC deploys, rotation |
| T12 | Integrity harm: stale or wrong rules mislead users | Financial loss, trust | Freshness SLA, confidence downgrades, golden tests, "verified on" badges, conservative defaults |
| T13 | Users entering card numbers or OTPs | Over-collection | Luhn detection, copy that says "we never need them", no such fields |
| T14 | Phishing that impersonates us | User harm | Public statement "we never ask for card numbers/OTP", DMARC/SPF/DKIM on our email domain |

### 18.15 Backup and recovery [Engineering]

- **Managed PostgreSQL:** automated daily backups + point-in-time recovery (14 days). **RPO ≤ 5 minutes. RTO ≤ 4 hours** (MVP targets).
- **Logical dump** daily to a separate project or bucket with object lock. 35-day retention. Encrypted.
- **Object storage:** versioning on the source-documents bucket (knowledge evidence is precious). No versioning on receipts (deletion must be real).
- **Quarterly restore drill:** restore to staging, run the golden suite and the audit-chain verification, and record the elapsed time.
- **Knowledge-base export:** a nightly signed JSON export of all published rule versions and citations. This gives a second, human-readable recovery path for the most expensive asset.

### 18.16 Incident and breach response [Legal requirement + Engineering]

| Step | Deadline | Owner |
|---|---|---|
| Detect, triage, contain | Immediately | On-call engineer |
| **CERT-In report** for incident types listed in Annexure I | **Within 6 hours** of noticing [Verified] | Designated CERT-In point of contact |
| Notify affected users (nature, likely consequences, mitigation, steps for them, contact) | **Without delay** (R7) [Verified] | Privacy lead |
| Intimate the Data Protection Board | Without delay, plus a **detailed report within 72 hours** (R7) [Verified] | Privacy lead + counsel |
| Post-incident review | 2 weeks | Team |

The runbook, contact list, notification templates and a log of decisions are kept in the repo (`docs/runbooks/incident.md`) and rehearsed twice a year.

### 18.17 Legal requirements vs engineering recommendations

- **Legal requirements (verified):** DPDP notice, consent, withdrawal, safeguards, breach notices, 1-year retention of logs and data (R6/R8), rights within 90 days, children's rules. CERT-In 6-hour reporting, 180-day logs and NTP. CCPA substantiation and no dark patterns. No storage of card data beyond what RBI permits.
- **Engineering recommendations (ours):** no last-four storage, India-region hosting, field-level envelope encryption, crypto-shredding, maker-checker, hash-chained audit, 15-day DSR SLA, 18+ only, no SMS, no LLM on user data in the MVP.
- **Open legal questions:** listed as [Legal review] above and collected in [17-risks-decisions-mvp.md](17-risks-decisions-mvp.md) §23.3.
