# Part 16: Development Roadmap

Covers section 22.

[Assumption] Durations assume **2 engineers** (one backend-leaning, one full-stack), a **part-time rule analyst** from week 1, and **part-time legal counsel**. A solo founder should multiply the durations by roughly 1.6–2×. The order matters more than the dates.

---

## 22. Development Roadmap

```mermaid
gantt
    title Indicative roadmap (start December 2026)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    section Groundwork
    Phase 0 Legal + data groundwork        :p0, 2026-12-07, 4w
    section Build
    Phase 1 Foundation                     :p1, 2026-12-14, 6w
    Phase 2 Core intelligence              :p2, after p1, 8w
    Phase 3 Reward verification            :p3, after p2, 6w
    section Launch
    Private beta (MVP)                     :milestone, m1, after p3, 0d
    section Grow
    Phase 4 Personalisation                :p4, after p3, 6w
    Phase 5 Advanced capabilities          :p5, after p4, 12w
```

Most DPDP Rules obligations apply from about **13 May 2027** [Verified, date computed]. That is around the private beta, so compliance is built in from Phase 1, not retrofitted.

### Phase 0: Legal and data groundwork (parallel, about 4 weeks, no product code)

| Item | Detail |
|---|---|
| Tasks | Engage counsel on: the privacy notice and DPDP mapping, terms of use and disclaimers, the copyright/terms position on storing and quoting issuer documents, the scope of the R8(3) retention, CCPA claims and dark-pattern review of the copy, and whether referral arrangements would be acceptable. Choose the MVP catalogue (15–25 card variants from 4–5 issuers, ~20 merchants). Collect official source documents. The analyst drafts golden scenarios by hand |
| Deliverables | Legal memo with decisions. Source pack per card. Draft golden scenarios (≥ 8 per card). Privacy notice v1 draft |
| Done when | Every [Legal review] item in Section 23.3 has an owner and a date. Sources are collected for all MVP cards |

### Phase 1: Foundation (about 6 weeks)

| Item | Detail |
|---|---|
| Tasks | Monorepo + CI (lint, types, import-linter, tests, gitleaks). Docker. GCP project in Mumbai: Cloud SQL, Cloud Run, Storage, KMS, Secret Manager, regional logs. IdP user and admin tenants (admin MFA). FastAPI skeleton (core, db, security, errors, problem+json). Alembic baseline for identity, catalogue, knowledge, sources, merchants and audit tables, **with triggers, exclusion constraints and domains**. Seeds (MCC, categories, GST rate). Registration with consent ledger. User cards CRUD. Public catalogue API. Admin shell. Source registry + upload checks. Citations with deterministic quote verification. **Structured rule-version editor (DSL v1)**. Maker-checker. Publish with validity. Hash-chained audit log. Next.js shell + card selection screen |
| Dependencies | Phase 0 decisions on the IdP and the privacy notice. Cloud accounts |
| Deliverables | Staging deployed through the pipeline. Analysts can publish verified rule versions. Users can register and add cards |
| Acceptance criteria | Author cannot approve their own version (403). Overlapping published validity is rejected by the DB. A published version and its children are immutable (H2, H3). IDOR matrix passes for `/me/cards`. Consent ledger is append-only. **The schema has no column capable of holding a card number.** At least 10 cards are published with citations |
| Testing | Integration tests for constraints and triggers. Role matrix. API tests. E2E: register → add cards. E2E: admin draft → review → publish |
| Definition of done | CI green. Deployed via the pipeline. Rule-publication runbook written. Architecture docs updated for any deviation |

### Phase 2: Core intelligence (about 8 weeks)

| Item | Detail |
|---|---|
| Tasks | Rules DSL evaluators with three-valued logic. Earn engine (rounding modes, exclusive groups, caps incl. shared, overflow, per-transaction). Fees + GST. Offer engine (compatible sets, empty set, dominance pruning). EMI engine. Valuation engine + profiles. Ranking, confidence, sensitivity analysis. Trace builder + template explanations. Optimizer service + persistence. Merchant/channel/MCC-evidence admin. Offer admin with lifecycle. User-asserted offers. Optimizer UI, results UI, trace drawer. Anonymous optimizer. Golden suites for every MVP card. Property tests. **End of phase (optional):** AI extraction assist + evaluation set |
| Dependencies | Phase 1. All MVP cards published with golden scenarios |
| Deliverables | A trustworthy optimizer for MVP cards and merchants |
| Acceptance criteria | F1–F21 and V1–V9 pass. Engine branch coverage ≥ 95%. No `float` in engines (lint). p95 < 300 ms for 5 cards. Every option shows sources, freshness, assumptions and a trace. F19/F20 produce the decision-critical questions and the winner flip. Stale rules lower confidence. Extraction (if built): false-confidence rate = 0 on the evaluation set |
| Testing | Unit + property + golden. Schemathesis on optimizer endpoints. E2E optimize journey. Performance baseline |
| Definition of done | The analyst can add a new card end to end without engineering help. The template explanations have been reviewed by counsel for claims language |

### Phase 3: Reward verification (about 6 weeks), then the MVP private beta

| Item | Detail |
|---|---|
| Tasks | Record purchases (from a result, or manually). Adjustments/refunds. Predictions (AT_TRANSACTION, revisions, cap re-allocation with advisory locks). Actual rewards per transaction and per statement. Reconciliation engine + hypothesis library + decision procedure. Questions and answers. Bank query template. Verification queue UI. Reminder emails (consent-gated). Export. **Deletion with the retention store and crypto-shredding**. Privacy settings. Grievance form. Incident runbook + CERT-In point of contact. Monitoring dashboards and alerts |
| Dependencies | Phase 2. Legal sign-off on retention and deletion |
| Deliverables | The complete Predict → Track → Verify loop. Beta launch |
| Acceptance criteria | R1–R11 pass. H5/H6 pass (new versions never alter old predictions). Deletion E2E (sign-in fails afterwards, encrypted fields unreadable, retention record present with expiry). Reminders don't send without consent. ZAP baseline shows no high findings. Restore drill done |
| Testing | Reconciliation unit + golden. Integration (advisory locks, back-dated inserts). Security suite. E2E verification journeys |
| Definition of done | Beta cohort onboarded. Product-health dashboard live. **Verification-entry rate is measured**, which is the key hypothesis metric |

### Phase 4: Personalisation (about 6 weeks)

| Item | Detail |
|---|---|
| Tasks | Spend-profile editor. Portfolio coverage engine (category returns, gaps, overlaps). Insights UI. Advisor simulation (re-allocation, lost rewards, fee waivers, caps, redemption realism). Thresholds and cooldowns. Official links. Advisor inbox. Optional AI narration with the numeric guard + consent purpose. Catalogue expansion toward ~50 cards |
| Dependencies | At least 2–3 months of beta data. Analyst capacity for more cards |
| Acceptance criteria | Advisor returns NO_CHANGE below the threshold (tests). Simulation subtracts rewards lost on existing cards and unwaived fees. Data-sufficiency labels shown. Narration guard tests pass, and the feature auto-disables above a 2% guard-failure rate |
| Definition of done | Recommendations are explainable line by line. No recommendation depends on unverified rules |

### Phase 5: Advanced capabilities (ongoing, each item gated)

| Capability | Gate before building |
|---|---|
| Paste-an-alert parsing (SMS/email text pasted by the user) | Consent purpose. Parsing tests per issuer template. No raw-text retention |
| Receipt OCR | `RECEIPT_PROCESSING` consent. Upload hardening (18.8). User confirmation of every field. Delete-after-extract |
| Shopping-URL analysis | Domain → merchant mapping only, unless counsel approves fetching. SSRF-safe fetcher. Respect merchant terms (no Amazon scraping) |
| Price comparison | Only through an authorised API under its terms (e.g. the Amazon Creators API needs 10 qualifying sales in 30 days). Decide the affiliate-neutrality and disclosure policy first |
| Merchant/bank data partnerships | Business agreements. Security review |
| Gmail / statement import / Account Aggregator | Section 18.13 feasibility: CASA assessment and Google policy fit for Gmail. A regulated partner for AA (credit-card data not currently available). Legal review |
| Hindi and regional-language UI, Android app, RLS, read replicas | Demand- or scale-driven |

### Smallest MVP that demonstrates the central idea

The smallest build that proves **Predict + Verify** is **Phases 1–3 with these cuts**:
- 10 cards from 3 issuers;
- 10 merchants;
- full payment only (no EMI);
- PRACTICAL and CONSERVATIVE profiles only;
- verified offers for 3 merchants plus user-asserted offers;
- per-transaction actual entry (statement-level comes next);
- no AI anywhere: the analyst enters rules manually, and explanations are templates.

That is about **10–12 weeks for two engineers**. It still exercises every hard part: versioned and cited rules, three-valued uncertainty, three rankings, immutable predictions, hypothesis-based reconciliation, and privacy-by-design. The full recommendation is in Section 25.
