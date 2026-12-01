# CardMetric: Credit Card Intelligence Engine. Architecture

**Status:** Proposed architecture v1.0 (for review). **Reference date:** 1 December 2026. **Audience:** the founding team and the engineers, analysts and counsel who will build and review the product.

> We are not building another app to manage credit cards. We are building an intelligence engine that helps people make the best payment decision with the cards they already hold, and then checks whether they received the benefits they expected.

## How to read this

| # | Section | File |
|---|---|---|
| 1 | Executive Summary | this file |
| 2–5 | Product Definition · Scope and Non-Goals · Product Modules · User Workflows | [01-product-and-workflows.md](01-product-and-workflows.md) |
| 6–7 | High-Level System Architecture · Detailed Module Architecture | [02-system-architecture.md](02-system-architecture.md) |
| 8 | Technology Stack | [03-technology-stack.md](03-technology-stack.md) |
| 9–10 | Database Schema · ER Diagrams | [04-database.md](04-database.md) |
| 11 | Backend Folder Structure | [05-backend.md](05-backend.md) |
| 12 | REST API Specification | [06-api.md](06-api.md) |
| 13 | **Purchase Optimization Algorithm** | [07-purchase-optimization.md](07-purchase-optimization.md) |
| 14 | Reward Valuation Algorithm | [08-reward-valuation.md](08-reward-valuation.md) |
| 15 | Reward Reconciliation Architecture | [09-reward-reconciliation.md](09-reward-reconciliation.md) |
| 16 | AI Architecture | [10-ai-architecture.md](10-ai-architecture.md) |
| 17 | Data Ingestion Architecture | [11-data-ingestion.md](11-data-ingestion.md) |
| 18 | Security, Privacy and Regulatory Architecture | [12-security-privacy.md](12-security-privacy.md) |
| 19 | Frontend Architecture | [13-frontend.md](13-frontend.md) |
| 20 | Testing Strategy | [14-testing.md](14-testing.md) |
| 21 | Deployment Architecture | [15-deployment.md](15-deployment.md) |
| 22 | Development Roadmap | [16-roadmap.md](16-roadmap.md) |
| 23–25 | Technical Risks · Architectural Decisions · Final MVP | [17-risks-decisions-mvp.md](17-risks-decisions-mvp.md) |
| n/a | Sources and verification register | [appendix-sources.md](appendix-sources.md) |
| n/a | **Companion:** user-flow and interaction specification (screens, journeys, states) | [../user-flows/README.md](../user-flows/README.md) |

**Labels used throughout**

| Label | Meaning |
|---|---|
| **[Verified]** | Checked against a primary source on or around 1 Dec 2026. Citation in the appendix |
| **[Recommendation]** / **[Engineering]** | Our design choice, open to challenge |
| **[Assumption]** | A working assumption to confirm (e.g. a target, a cost, an inferred value) |
| **[Future]** | Deliberately deferred |
| **[Legal review]** | Must be answered by qualified Indian counsel. Nothing here is legal advice |

---

## 1. Executive Summary

### What we're building

An India-first engine that, for any purchase, compares the credit cards a user already holds and returns three separate answers, each with sources and stated uncertainty:
- the **lowest amount payable now**;
- the **highest expected rewards**;
- the **lowest effective cost**.

After the purchase, it stores an immutable prediction, lets the user record what the bank actually credited, and explains any difference using the same rules engine. Over time, it shows how well the user's cards cover their spending and suggests a new card only when the net benefit is material. That includes saying "you don't need one". The saved cards are inputs. **No wallet, no payments, no bill pay, no expense tracking, no bank credentials.**

### The architecture in one paragraph

A **modular monolith**: FastAPI + Pydantic + SQLAlchemy on **PostgreSQL**, with a Postgres-backed job queue and no Redis. One container image runs as `api` and `worker`. A Next.js + TypeScript frontend uses a client generated from the backend's OpenAPI schema. Hosting is in **India**: Google Cloud Mumbai, with Vercel Pro for the frontend.

At its centre are **pure, deterministic calculation engines** (rules, rewards, offers, EMI, valuation, ranking, reconciliation) that use `Decimal` only. They read a **bitemporal, versioned card-rule knowledge base**. In that knowledge base:
- every rule carries a citation to an official issuer document;
- every version passes **maker-checker** review and golden-scenario tests before publication;
- published versions are immutable, so a December purchase is always checked against December's rules.

Uncertainty is first-class:
- **three-valued logic** (TRUE / FALSE / UNKNOWN);
- **expected / worst / best** results;
- a **sensitivity analysis** that asks the user only the questions that would change the winner.

**AI is used only where it is safe.** It drafts rule candidates from official documents (with deterministic quote verification and human approval), and later narrates finished calculations under a numeric guard. It never calculates, decides or publishes. **In the MVP no user data goes to any LLM.**

### What I found that changes the brief (be critical)

1. **The hardest part is data operations, not code.** Keeping ~25 cards' rules correct is continuous human work. Build the admin and verification tooling first, and the AI extraction later.
2. **Real terms are already messy.** Checking the three example cards on 1 Dec 2026 found:
   - HDFC Regalia Gold changed to 5 RP per ₹200 on 15 May 2026, and its page lists **two different statement-credit values**;
   - **Amazon isn't a SimplyCLICK 10X partner** (only 5X, capped);
   - SimplyCLICK's 5X cap wording supports two readings worth 2,000 points on a ₹2.5 lakh spend.

   This is exactly why rules need citations, human verification, and explicit handling of ambiguity.
3. **There is no legitimate merchant-offer feed.** Amazon.in's Conditions of Use prohibit robots and data mining. PA-API 5 is deprecated, and its successor exposes no bank offers. Bank APIs are partner-only. **The MVP uses analyst-curated offers plus "offers you see at checkout" entered by users.**
4. **The MCC and cap usage are unknowable before payment.** The engine shows ranges and assumptions instead of false precision.
5. **Verification depends on users entering actual rewards.** It is the main product risk, so it is measured from day one, with statement-level entry and reminders to reduce friction.
6. **The optional integrations are mostly not open to an ordinary startup:**
   - Account Aggregator data users must be regulated entities, and credit cards aren't a listed data type.
   - Gmail read scopes are "restricted" and require an annual third-party security assessment.
   - Android SMS reading is restricted by Play policy.

   The product is designed to be fully useful without any of them.
7. **Privacy law shapes deletion.** Most DPDP Rules 2025 obligations apply from about 13 May 2027. Rule 8(3) requires at least one year of retention of personal data and logs, even after account deletion. The design uses **hard deletion + crypto-shredding + a sealed, auto-expiring retention store**, with the exact scope set by counsel. CERT-In requires **6-hour incident reporting and 180-day logs**, so logs stay in India for 400 days.

### Key decisions

Bitemporal immutable rule versions · rules as typed data, not code · three rankings instead of one "savings" number · options = card × payment mode × compatible offer set, with offer stacking never assumed · immutable predictions reconciled against transaction-date rules · six honest reconciliation statuses that never claim "bank error" · no card numbers (not even the last four digits) · email/Google sign-in, no SMS · Postgres only. Full list: [Section 24](17-risks-decisions-mvp.md).

### MVP and timeline

Phases 1–3 (foundation → core intelligence → reward verification) take about 20 weeks for two engineers plus a part-time rule analyst, leading to a private beta around May 2027. The **smallest build that proves Predict + Verify** (10 cards, 10 merchants, full payment only, no AI) is about **10–12 weeks**. The beta's key metric is the **verification-entry rate**, with a target of ≥ 30% of recorded purchases ([Section 25](17-risks-decisions-mvp.md)).

### Immediate next steps

1. Engage counsel on the 12 open legal questions ([Section 23.3](17-risks-decisions-mvp.md)).
2. The analyst collects official documents for the first 10 cards and hand-writes golden scenarios.
3. Build the knowledge-base schema with its immutability triggers and exclusion constraint, the rules DSL v1 with three-valued evaluators, and the citation workflow. These are the parts everything else depends on.
