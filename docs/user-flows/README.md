# CardMetric: User-Flow and Interaction Specification

**Status:** v1.0 for review. **Reference date:** 1 December 2026. **Audience:** UI/UX designers and frontend developers who will build wireframes and screens. Product, analysts and reviewers will also use it.
**Companion document:** [Architecture v1.0](../architecture/README.md). This spec describes *how people move through the product*. The architecture describes *how the system computes and stores what they see*. Where they touch, this document cites the architecture section, so the screens never promise behaviour the backend doesn't have.

## Document map

| # | Section | File |
|---|---|---|
| 1–3 | Product Understanding · Core User Personas · Goals and Non-Goals | this file |
| 4–7 | Information Architecture · Sitemap · Navigation · High-Level Journey | [01-information-architecture.md](01-information-architecture.md) |
| 8–9 | First-Time Onboarding · Detailed Flows for All 10 Features | [02-onboarding-and-feature-flows.md](02-onboarding-and-feature-flows.md) |
| 10 | Screen-by-Screen Specifications | [03-screen-specifications.md](03-screen-specifications.md) |
| 11–12 | End-to-End Journeys A–F · Mermaid User-Flow Diagrams D1–D12 | [04-journeys-and-diagrams.md](04-journeys-and-diagrams.md) |
| 13–15 | Administrator Workflows · States · Edge Cases | [05-admin-states-edge-cases.md](05-admin-states-edge-cases.md) |
| 16–19 | MVP Flow · Future Flows · UX Recommendations · Final Recommended UX | [06-phases-and-recommendations.md](06-phases-and-recommendations.md) |

**Phase tags** used on every feature and screen: **[MVP]** Core Purchase Intelligence · **[P2]** Reward Verification · **[P3]** Personalisation · **[P4]** Advanced Input Methods · **[Admin]** internal tool (built in MVP).

**Worked example used throughout:** the user holds HDFC Regalia Gold (Card A), SBI SimplyCLICK (Card B) and Amazon Pay ICICI (Card C), and wants to buy an iPhone on Amazon for ₹1,50,000. The card terms follow the issuers' official published terms as retrieved on 1 Dec 2026. The HDFC ₹5,000 offer is hypothetical. The numbers come from the architecture's worked example ([§13.8](../architecture/07-purchase-optimization.md)).

---

## 1. Product Understanding

### 1.1 What CardMetric is, in one breath

CardMetric tells you **which of your own credit cards to pay with**, shows the arithmetic and the official source behind every number, and later **checks whether you actually got the rewards** you were promised. It isn't a wallet, a bill-pay app or an expense tracker. Your cards are just the inputs.

### 1.2 The three pillars drive the whole experience

| Pillar | User question | Where it lives in the app | What the user does |
|---|---|---|---|
| **PREDICT**: before payment | "Which card should I use for this?" | **Compare** (Smart Purchase), reachable in one tap from anywhere | Describe a purchase, then read three rankings and the explanation |
| **VERIFY**: after rewards arrive | "Did I get what I should have?" | **Rewards** (purchases + reward checks) | Record the purchase, enter what was credited, read the verdict |
| **OPTIMIZE**: over time | "Are my cards right for how I spend?" | **Insights** (portfolio + Card Advisor) | Review coverage and missed benefits, and occasionally a new-card suggestion (often "you're fine") |

### 1.3 What the system can and cannot know (this shapes every screen)

| The system **knows** | The system **cannot know** unless the user tells it | Therefore the UI must |
|---|---|---|
| Verified, versioned card rules with sources and dates | The merchant category code (MCC) the bank will assign | Show ranges and a confidence level, never false precision |
| Offers that analysts verified, with validity dates | Offers visible only at the user's checkout | Let users add "an offer I can see" (marked unverified) |
| Purchases the user recorded | Purchases the user didn't record (they affect monthly caps) | State the cap assumption and offer to correct it |
| The user's answers (e.g. Prime membership) | Which card was really used, what was really credited, refunds | Always ask. Never infer the card from a receipt |
| Rule changes, and when they took effect | Whether the bank will credit late, reverse or correct | Use honest reconciliation statuses and never accuse the bank |

### 1.4 Critical observations on the brief

1. **"Reward Leakage Detection" is the right capability but the wrong label for users.** "Leakage" implies a culprit. In the UI it is a **Reward check**, and a shortfall is shown as "Difference requiring investigation" only when nothing in the rules explains it.
2. **"Explainable AI Recommendations" should not lead with AI.** The numbers come from deterministic code. The explanation panel is called **"Why this card?"**. In the MVP its text is generated from the calculation itself. An AI-written summary is an optional later layer, labelled as such.
3. **An eight-item navigation is too much,** especially on a phone, and making "My Cards" a top-level tab invites a wallet feel. Section 6 proposes four pillar tabs plus a "You" menu.
4. **Pasting a shopping URL can't fetch prices in the MVP.** Amazon.in's Conditions of Use prohibit robots and data mining, and no authorised API exposes bank offers (architecture [§17](../architecture/11-data-ingestion.md)). A "supported URL" therefore means **we recognise the shop**. The user always types the price.
5. **Your staging puts all purchase recording in Phase 2. The architecture ships verification earlier,** because it is the product's riskiest hypothesis. Recommendation: include a one-tap **"I bought this"** in the MVP that only saves the purchase and its expected rewards. Then, when Phase 2 ships, users already have history to verify. This is marked as a recommendation, not as existing MVP scope (Section 16.3).
6. **Asking questions up front kills onboarding.** Facts such as Prime membership, statement date or offer usage are asked **only when they change a result**, at the moment they matter.

---

## 2. Core User Personas

| | **P1: The multi-card optimiser** | **P2: The reward auditor** | **P3: The big-ticket occasional buyer** | **P4: The rule analyst** (internal) | **P5: The reviewer / publisher** (internal) |
|---|---|---|---|---|---|
| Snapshot | Aditya, 29, Bengaluru, software engineer. 3–4 cards. Shops online weekly | Meera, 38, Mumbai, chartered accountant. 3 cards. Tracks points in a spreadsheet | Ravi, 46, Pune, small-business owner. 2 cards. Buys electronics/appliances a few times a year | Analyst on the CardMetric team who keeps card rules current | Senior analyst who checks and publishes |
| Main job | Pick the best card at checkout in under 30 seconds | Confirm bonus points arrived. Know why if they didn't | Get one clear, trustworthy answer for a large purchase, including EMI | Turn bank documents into verified rules | Make sure nothing unverified reaches users |
| Pillar | PREDICT | VERIFY | PREDICT | Knowledge base | Knowledge base |
| Device / context | Phone, at checkout, impatient | Laptop or phone, evenings, after statements | Phone or laptop, planning ahead | Laptop, admin panel | Laptop, admin panel |
| Frustrations | Too many rules. Offers change constantly | Banks show points per statement. No way to tell if caps applied | Jargon. Fears hidden costs | Long PDFs. Ambiguous wording | Errors that scale to every user |
| What wins them | The fast compare bar, decisive ranking, short explanation | Reward checks with specific causes, statement-level entry, a bank-query template | Plain language, "effective cost", EMI cost shown honestly | Side-by-side source viewer, quote verification, AI drafts | Field-level diffs, impact report, maker-checker |
| What loses them | Long forms, onboarding questions | Vague "may vary" answers | Pressure to apply for cards | Re-typing data | Opaque AI output |

**Design priority:** P1 sets the speed bar, P2 sets the depth bar, P3 sets the clarity bar. P4/P5 get an efficient, strict admin tool.

---

## 3. Product Goals and Non-Goals

### 3.1 Goals (UX-measurable)

| Goal | Measure ([Assumption] targets) |
|---|---|
| Time from opening the app to a ranked result | ≤ 30 s for a returning user (P1) |
| Users understand why a card won | ≥ 80% open "Why this card?" at least once in their first 3 comparisons. Fewer than 10% report "didn't understand" |
| Honest uncertainty | Every result shows confidence and assumptions. Zero results without a source and a verification date |
| Closing the loop [P2] | ≥ 30% of recorded purchases get actual rewards entered within 60 days |
| Explanations land [P2] | ≥ 80% of reward checks end Matched or Difference explained |
| No pressure | Advisor shows no more than 1 active new-card suggestion. "No change needed" is a first-class outcome |

### 3.2 Non-goals (and the UX guardrail for each)

| Not building | Guardrail in the experience |
|---|---|
| Card wallet | No card art gallery, no card numbers, no balances, limits or due dates. Cards appear as small text chips. My Cards sits under "You", not as a main tab |
| Bill payment / payments | No "Pay" buttons anywhere. The flow says "Buy on the merchant's site, then come back" |
| Expense tracker | No budgets, no spending categories editor, no monthly-spend charts as a goal. Insights talk about *card coverage*, never *how much you spend* |
| Card marketplace | No "Apply now" banners. Advisor links say "Opens HDFC Bank's website". No sponsored placements |
| Generic chatbot | No chat box. Questions appear only as specific, answerable prompts |
| Mandatory integrations | Gmail, bank linking and statement upload never appear in the MVP. Later they are optional, separate and consent-gated |
| Encouraging spending | Never "spend ₹X more to unlock…". Milestones are described factually, without nudges |

---

## Changes this spec makes to the architecture (to keep the two consistent)

| # | Change | Architecture section affected | Status |
|---|---|---|---|
| C1 | UI ranking labels: **Best immediate price** (= lowest payable now), **Highest reward value**, **Lowest estimated effective cost** | [§13.7](../architecture/07-purchase-optimization.md), [§19](../architecture/13-frontend.md) | Labels only. Logic unchanged |
| C2 | Navigation becomes four pillar tabs (Home, Compare, Rewards, Insights) + a "You" menu (My Cards, Settings). Routes keep the architecture's names | [§19.2](../architecture/13-frontend.md) | Updated with a note |
| C3 | Card Advisor recommendations get a **SAVED** status | [§9.10](../architecture/04-database.md) `card_recommendations.status` | Updated |
| C4 | Issuer-published **eligibility criteria** text (with citation) shown on cards and advisor suggestions. We never assess the user's eligibility | [§9.5](../architecture/04-database.md) `card_rule_versions` | Updated |
| C5 | **User feedback** table for "Request this card", "Report an issue with this card's info" and advisor dismissal reasons | [§9](../architecture/04-database.md) | Updated |
| C6 | Portfolio adds **missed benefits on held cards**: re-evaluating recorded purchases with the user's other cards under the rules in force on each date | [§7.12](../architecture/02-system-architecture.md) | Updated |
| C7 | UX phase names map onto architecture phases (UX MVP = arch. Phases 1–2. UX P2 = arch. Phase 3. UX P3 = arch. Phase 4. UX P4 = arch. Phase 5) | [§22](../architecture/16-roadmap.md) | Mapping only. See Section 16.3 for the recommendation about "I bought this" |
