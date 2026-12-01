# Part 11: Data Ingestion and Source Management

Covers section 17. For the citations behind [Verified] items, see [appendix-sources.md](appendix-sources.md).

---

## 17. Data Ingestion Architecture

### 17.1 What we need and where it can legitimately come from

| Data | Primary source | Acquisition method | Refresh | MVP |
|---|---|---|---|---|
| Card reward rules, caps, exclusions | Issuer product page, reward-points T&C PDF, product-change notices | Analyst upload or registered-URL fetch | Weekly change check, plus quarterly full re-verification | Yes |
| Card fees and fee waivers | Issuer fee schedule / MITC / Key Fact Statement | Same | Same | Yes |
| Redemption options and values | Issuer rewards-catalogue pages and T&Cs | Same | Monthly | Yes |
| Merchant promotions (bank offers on merchant sites) | Issuer offer pages, merchant offer T&C pages | **Analyst curation** for a few merchants. **User-asserted offers** | Daily during sale events, weekly otherwise | Yes |
| Merchant identity and MCC evidence | Issuer documents naming MCCs, analyst research, aggregated user-reported MCCs (with consent) | Admin tooling | Continuous | Yes |
| Product prices | **The user enters the price.** Affiliate APIs only under their program terms | n/a | n/a | No |

Why official issuer sources are the anchor: RBI's 2025 Credit Card Directions require issuers to make reward-programme benefits transparent and available on their websites [Verified, ¶72]. That makes the issuer's own published terms the authoritative, citable source for card rules.

### 17.2 Source tiers

| Tier | Examples | Allowed use |
|---|---|---|
| **T1: Official issuer/merchant** | Issuer T&C PDFs, product pages, fee schedules, MITC/KFS, official offer pages | Can back a published rule or offer (citation required) |
| **T2: Official but indirect** | Issuer emails or SMS forwarded by users. Network documentation | Lead for an analyst. Can back a rule only with a T1 confirmation, or reviewer sign-off noting the evidence |
| **T3: Unofficial** | Blogs, forums, news, comparison sites | **Leads only.** Never a citation |

The **official-domain allowlist** is maintained per issuer. It must handle domain migrations: during research, HDFC's and ICICI's `.com` domains redirected to `hdfc.bank.in` and `icici.bank.in` [Verified]. The allowlist stores both, plus the redirect evidence.

### 17.3 Acquisition methods and their legal and technical limits

| Method | When we use it | Conditions |
|---|---|---|
| **Analyst upload** | Default for PDFs and anything behind interactive pages | Store the hash, URL and retrieval date. `storage_policy` per the legal review (internal evidence copy vs link-only). [Legal review: copyright in issuer documents; internal archival and short quotations] |
| **Registered-URL fetch** (`source_watches`, `fetch_policy=AUTO`) | Public, static official pages and PDFs, weekly | Only after a per-source review: (1) robots.txt allows it, (2) the site's terms don't prohibit automated access, (3) no login, CAPTCHA, paywall or anti-bot circumvention, (4) identifiable User-Agent with a contact URL, (5) at most one request per URL per check, with backoff, (6) we fetch only registered URLs and do not crawl. If a review finds restrictions, the source is set to `MANUAL_ONLY` |
| **Merchant sites** (e.g. Amazon.in) | **Not fetched** | Amazon.in's Conditions of Use exclude "any use of data mining, robots, or similar data gathering and extraction tools" and "any collection and use of any product listings, descriptions, or prices" [Verified, accessed 1 Dec 2026]. We don't scrape merchants. Offers come from issuer pages, analyst curation, and user assertions |
| **Affiliate / product APIs** | Phase 5, only if a clear user benefit exists | Amazon's PA-API 5 is deprecated. Its replacement, the Creators API, requires Associates enrolment and at least 10 qualifying sales in the past 30 days. Its offer fields don't include bank/card offers [Verified]. Using it creates an affiliate relationship, which affects the product's neutrality and disclosure duties (Section 18.12). Flipkart's affiliate API documentation is dated and its onboarding status is unverified |
| **Bank APIs** | Not available for this purpose | Bank developer portals (HDFC, ICICI, Axis) offer partner-only APIs after approval and agreements. No public reward-rule or offer-catalogue API was found [Verified for HDFC. ICICI/Axis partially]. A partnership is a business-development track, not an engineering assumption |
| **User-asserted offers** | MVP | The user types what they see at checkout (issuer, amount/percent, cap, minimum, payment mode, validity). Stored as `provenance=USER_ASSERTED`, private to that user, auto-expiring. Labelled "offer you entered (not verified)" in results |

Scraping is not just a technical question. Website terms are contractual. Unauthorised access to computer systems is addressed in the IT Act. Copying databases or documents raises copyright questions. **Any automated collection beyond the reviewed, registered official URLs needs a legal review first.** [Legal review]

### 17.4 Ingestion pipeline

```mermaid
flowchart TD
    subgraph Detect
        W["source_watches scheduler (worker)"] --> F["Polite fetch of registered URL"]
        F --> N["Normalise: strip boilerplate, scripts, dates, session tokens"]
        N --> H{"Normalised content hash changed?"}
        H -->|no| W1["Update last_checked_at"]
        H -->|yes| S["Store new source_document; text diff vs previous"]
        U["Analyst upload"] --> S
    end
    subgraph Understand
        S --> C["Classify: doc type, cards mentioned (AI advisory) + deterministic diff summary"]
        C --> T["Create review task: priority by affected cards x user count"]
        T --> X["Optional AI extraction job (Section 16)"]
    end
    subgraph Decide
        X --> R["Analyst drafts rule version / offer from candidates or manually"]
        T --> R
        R --> V["Reviewer verifies against source (maker-checker)"]
        V --> G["Golden scenarios + impact report"]
        G --> P["Publisher sets valid_from/valid_to and publishes"]
    end
    P --> A["Audit log, cache invalidation, freshness reset, notify affected users if material"]
```

**Normalisation for change detection.** Hash the *normalised text* (or, for PDFs, the extracted text layer), not the raw bytes. Pages carry rotating tokens, timestamps and recommendations that would otherwise trigger false changes. Normalisation rules are per source, and they are code-reviewed.

**Impact report before publishing.** For the draft version, the service computes:
- which golden scenarios change, and by how much;
- how many users hold the card;
- how many open predictions (AWAITING_REWARDS) fall in the new validity period.

This report is attached to the approval.

**Material change notification.** If a published change reduces expected rewards for a card a user holds (for example, a devaluation), the user gets an in-app notice, and an email if they consented to it: "From 15 May 2026, Regalia Gold earns 5 points per ₹200 (was 4 per ₹150)."

### 17.5 Verification, freshness and versioning

| Mechanism | Rule |
|---|---|
| **Verification** | Every published rule, cap, fee and redemption row has a citation with a verified quote. Reviewer ≠ author |
| **Freshness SLA** | `last_verified_on` = latest `rule_version_verifications` row. **Older than 90 days → stale**: results show "rules last verified N days ago", and confidence is capped at MEDIUM. Older than 180 days → confidence LOW and a banner. Offers expire automatically at the end of `valid_during` |
| **Re-verification** | Quarterly per card (sooner if a source changed). An unchanged outcome adds a verification row without creating a new version |
| **Versioning** | Bitemporal (Section 9.12): issuer changes create new valid periods; our corrections supersede within the same period |
| **Effective dates** | `valid_from` comes from the document's stated effective date. If none is stated, the analyst uses the earliest date we can evidence (document date / first fetch) and records the assumption in `change_summary`. Confidence is lowered until confirmed |

### 17.6 Failure handling

| Failure | Handling |
|---|---|
| Fetch error / blocked / 4xx-5xx | Exponential backoff. After 3 consecutive failures → `source_watches.status = PAUSED`, plus an analyst task. Never escalate to circumvention |
| Document is a scanned image | Mark "needs OCR". The analyst transcribes manually or runs OCR, and quotes are then verified against the OCR text (lower confidence) |
| Extraction failed / refused / invalid | `NEEDS_MANUAL` (Section 16.6). Manual entry in the same editor |
| Conflicting sources (e.g. two values on one page) | Both are recorded. The engine uses the conservative value with `CONFLICTING_SOURCE_VALUES`. An analyst task is opened to resolve it with the issuer's other documents or customer care, documented as T2 evidence |
| Ambiguous wording (e.g. what a cap applies to) | The analyst picks one interpretation, cites it, and records the other as an `unmodelled_term` (impact UNKNOWN). Reconciliation tests both (`ALT_CAP_INTERPRETATION`), and aggregated actual results inform a later correction |
| Terms the DSL can't express (milestones with vouchers, tiered category caps, registration-based promotions) | Stored as `rule_unmodelled_terms` with impact. Shown in traces. Confidence is lowered when relevant. A DSL extension is proposed if the pattern recurs across cards (bump `rules_schema_version`) |
| Offer without clear terms (e.g. a banner without T&C) | Not published as VERIFIED. At most it is a note for the analyst. Users can still assert it themselves |

### 17.7 Unsupported information policy

We do **not** publish:
- rates from T3 sources;
- "expected" future devaluations;
- inferred MCCs presented as facts;
- offer stacking without a source;
- point values above the issuer's stated value (except our labelled transfer estimates).

When we don't know something, the product says so, with the date of the last check.
