# Part 1: Product, Scope, Modules and User Workflows

Covers sections 2 to 5 of the architecture. Labels used throughout ([Verified], [Recommendation], [Assumption], [Future], [Legal review]) are defined in [README.md](README.md).

---

## 2. Product Definition

### 2.1 What we are building

CardMetric (working name) is a **credit-card intelligence engine** for Indian consumers. It answers three questions for people who already hold several credit cards:

| When | Question the user has | What CardMetric does |
|---|---|---|
| Before paying | "Which of my cards should I use for this purchase, and why?" | Calculates the outcome for every card the user holds, using verified card rules and offers, and ranks them three ways |
| After paying | "Did I actually get the rewards I was supposed to get?" | Stores the prediction, records the purchase, compares it with the rewards the user reports, and explains any difference |
| Over time | "Are my cards right for how I actually spend?" | Analyses the purchases the user chose to record, finds coverage gaps, and only suggests a new card when the net benefit is material |

The product is **Predict → Track → Verify → Optimize**. The user's saved cards are *inputs* to the engine. They are not the product.

### 2.2 The exact problem

| Problem | Why it is hard today | What the engine does about it |
|---|---|---|
| Reward rules are complex | Base rates, accelerated rates, partner lists, caps per cycle, exclusions by MCC, minimum amounts, different rounding ("4 points per ₹150 spent" means ₹149 earns 0) | Models the rules as versioned, typed data and evaluates them deterministically |
| Rules are scattered and change | T&C PDFs, MITC documents, product pages and offer pages. Devaluations are announced quietly | Source registry, change detection, human-verified publication, effective dates |
| Offers are conditional | Issuer, card variant, network, payment mode, minimum amount, once-per-card limits, sale windows, and stacking restrictions | Offer conditions plus an explicit compatibility model. Unknowns are surfaced, never assumed away |
| Point values are opaque | One point can be worth ₹0.20 as statement credit and ₹0.50 on a travel portal | A valuation engine with realistic, documented, user-adjustable profiles |
| Nothing checks the result afterwards | Users rarely check whether bonus points were credited. If points are short, they can't tell why | An immutable prediction snapshot plus a reconciliation engine that tests specific hypotheses |

### 2.3 Core value proposition

> **Know before you pay. Check after you pay.** Every number is calculated by code, traced to an official source with a verification date, and honest about what is uncertain.

### 2.4 Product principles and their architectural consequences

| # | Principle | Architectural consequence |
|---|---|---|
| P1 | Code does the calculating. AI only helps explain. | Pure, deterministic calculation engines with no I/O and no LLM calls. The LLM only sees finished calculation traces (Section 16) |
| P2 | Every number has a source and a date | Each production rule row references a `source_citation`. A rule version cannot be published without citations (DB constraint plus a service check) |
| P3 | Uncertainty is first-class | Three-valued logic (TRUE / FALSE / UNKNOWN) in the rule evaluator. Results carry *expected*, *worst-case* and *best-case* values plus explicit assumptions |
| P4 | History is immutable | Bitemporal, append-only rule versions. Predictions and traces are never updated. Reconciliation uses the rules in force on the transaction date |
| P5 | Privacy through minimisation | No card numbers (not even the last four digits), no bank credentials, no inbox access. The MVP sends no user data to any LLM |
| P6 | User value over engagement | The ranking function has no commercial inputs. The Card Advisor may say "no new card" and has cooldowns |
| P7 | Focus | Every table and endpoint maps to one of the seven modules. There is no wallet, bill-pay or expense-tracking surface |

### 2.5 Hard truths: challenging the brief

The brief is strong. These points will decide whether the product works, and the architecture is shaped around them.

1. **The hard part, and the real cost, is data operations, not code.** About 25 cards × several rule changes a year, plus merchant offers that change weekly during sale seasons, is ongoing human work. Budget a part-time **rule analyst** role from day one and build the admin tooling *before* the AI extraction. For the first 15–25 cards, careful manual entry with maker-checker review is faster and safer than an extraction pipeline (see Phase 1 in Section 22).
2. **No verified public API for bank-card merchant offers exists** (see Section 17 and [appendix-sources.md](appendix-sources.md)). The MVP uses admin-curated offers for a few top merchants, plus **user-asserted offers**: the user types the offer they can see at checkout, and the engine checks it against the card's rules. This avoids scraping merchant sites, and it is honest.
3. **The MCC cannot be known before payment.** The acquiring bank assigns it, and one merchant can use several. The engine treats MCC-dependent conditions as UNKNOWN unless there is evidence, and shows the effect on the result.
4. **Reward caps depend on spending we cannot see.** If the user has already used the monthly accelerated-points cap on spending they didn't record, our prediction is too high. The engine states the cap assumption explicitly and shows the *worst-case* value if the cap is already used.
5. **Verification only works if users enter actual rewards.** This is the biggest *product* risk. The design reduces friction: one-tap "record purchase" from a recommendation, reminders on the expected posting date, and **statement-level entry** ("this statement: 1,240 points"), because many banks show points per statement and not per transaction. Measure the entry rate in the MVP before building anything else.
6. **Portfolio intelligence built on voluntary records is sparse and biased** (people record big purchases, not daily coffee). The advisor combines recorded purchases with a short **declared spend profile** and always reports how sufficient the data is.
7. **Some bank terms won't fit any rules language.** Those terms are stored as **unmodelled terms** on the rule version and shown to users ("This card has conditions we don't model: …"). They lower the confidence level instead of being silently ignored.
8. **Liability and trust.** A wrong recommendation costs a user real money. Conservative defaults, visible assumptions, and "last verified on" dates are product features, not legal decoration. Have the disclaimers and terms reviewed by a lawyer. [Legal review]

---

## 3. Scope and Non-Goals

### 3.1 In the MVP

| Area | MVP scope |
|---|---|
| Card catalogue | 15–25 popular card variants from 4–5 issuers, each with a published, human-verified rule version |
| Merchants | About 20 high-volume online merchants with channels and MCC evidence, plus "Other merchant + category" |
| Offers | Admin-curated offers for the top merchants during known sale windows. User-asserted offers |
| Optimizer | Full-payment comparison with three rankings, expected/worst-case/best-case values, decision-critical questions, a calculation trace and sources. No-cost-EMI comparison for cards whose EMI terms are modelled |
| Valuation | Conservative, Practical (default) and Travel profiles, plus a per-program user choice |
| Verification | Manual purchase recording (one tap from a recommendation, or a form). Refunds. Actual rewards per transaction or per statement. Reconciliation with the six statuses |
| Explanations | Template-generated explanations built from the trace. No LLM in the user path |
| Privacy | Purpose-specific consent, data export, account deletion, minimal data |
| Admin | Source registry, structured rule editor, maker-checker publishing, offer editor, audit log |

### 3.2 Deferred (with target phase)

| Capability | Phase | Why deferred |
|---|---|---|
| AI-assisted rule extraction | 2 (end) | Manual entry is faster for the first 25 cards. Extraction needs an evaluation set first |
| LLM-written natural-language explanations | 2–3 | Templates first. The LLM is added behind a numeric guard and a consent purpose |
| Portfolio insights, Card Advisor | 4 | Needs several months of recorded data |
| Receipt OCR | 5 | Adds file-handling risk. Manual entry proves the concept |
| Pasting an SMS or email alert text | 5 | Cheap, private and needs no permissions. Lower priority than the core features |
| Shopping-URL analysis or price fetch | 5 | Server-side fetching of URLs (SSRF risk) and merchant terms of service |
| Gmail OAuth, statement upload, Account Aggregator, bank partnerships | 5+ | Each has heavy regulatory or security-assessment requirements (Section 18) |

### 3.3 Explicitly not built, and the guardrails that enforce it

| Not doing | Guardrail in the architecture |
|---|---|
| Wallet / card management | `user_cards` has no number, expiry, CVV, limit, balance or due-date columns. The UI never shows a "cards" home screen |
| Bill payments / payment execution | No payment-gateway integration, no PCI scope, no outbound money movement anywhere in the system |
| Generic expense tracking | Transactions exist only to verify rewards. No budgets, no categories editor, no bank-sync |
| Card marketplace / affiliate-driven ranking | `rank()` takes no commercial input (enforced by a unit test on its signature and by code review). Advisor links go to official bank pages |
| General financial chatbot | No conversational endpoint. AI is used for narrow, validated tasks only |
| Collecting credentials, OTPs, UPI PINs | No such fields exist. Input validation rejects anything that looks like a 12–19 digit card number in free-text fields (Section 18) |

---

## 4. Product Modules

```mermaid
flowchart LR
    subgraph UserFacing["User-facing modules"]
        M2["M2 Purchase Optimizer"]
        M4["M4 Transaction Recording and Reward Verification"]
        M6["M6 Portfolio Intelligence"]
        M7["M7 Card Advisor"]
    end
    subgraph Engines["Deterministic engines"]
        RE["Rule evaluation and reward calculation"]
        VE["M3 Point valuation"]
        RC["Reconciliation"]
    end
    subgraph Knowledge["Knowledge"]
        M1["M1 Card Knowledge Base"]
        MO["Merchants and Offers"]
    end
    M5["M5 Explainability: traces and explanations"]
    M2 --> RE
    M2 --> VE
    M4 --> RE
    M4 --> RC
    M6 --> RE
    M7 --> RE
    M7 --> VE
    RE --> M1
    RE --> MO
    RE --> M5
    RC --> M5
```

| Module | Purpose | Main data | MVP |
|---|---|---|---|
| **M1 Card Knowledge Base** | Verified, versioned card economics: earn rules, caps, exclusions, fees, redemption options, expiry, sources | `card_products`, `card_rule_versions`, `reward_rules`, `reward_conditions`, `reward_caps`, `redemption_options`, `source_documents` | Yes |
| **M2 Purchase Optimizer** | Compare the user's cards for one purchase. Three rankings. Uncertainty and decision-critical questions | `purchase_scenarios`, `purchase_results`, `calculation_traces` | Yes (core) |
| **M3 Point Valuation** | Turn points into realistic rupee values under documented profiles | `redemption_options`, `unit_value_estimates`, user preferences | Yes |
| **M4 Recording & Verification** | Record the purchase, snapshot expected rewards, record actual rewards, reconcile | `user_transactions`, `reward_predictions`, `actual_rewards`, `reward_reconciliations` | Yes (core) |
| **M5 Explainability** | The trace of every calculation: rules, offers, caps, exclusions, assumptions, sources, freshness | `calculation_traces` (immutable) | Yes |
| **M6 Portfolio Intelligence** | Coverage of spending categories by the user's cards. Overlaps and gaps | `portfolio_snapshots`, `spend_profiles` | Phase 4 |
| **M7 Card Advisor** | Whether a new card would add material net value (it may say no) | `advisor_runs`, `card_recommendations` | Phase 4 |
| Supporting: Merchants & Offers | Merchant identity, channels, MCC evidence, verified and user-asserted offers | `merchants`, `merchant_channels`, `merchant_offers`, `offer_conditions`, `offer_compatibility` | Yes |
| Supporting: Identity, Consent & Privacy | Accounts, consent records, export and deletion | `users`, `user_consents`, `data_subject_requests` | Yes |
| Supporting: Ingestion & AI extraction | Source registry, change detection, AI-drafted rule candidates for human review | `source_watches`, `extraction_jobs`, `extraction_candidates` | Registry yes, AI in Phase 2 |
| Supporting: Admin & Audit | Rule editor, maker-checker, audit log | `admin_users`, `audit_logs` | Yes |

---

## 5. Complete User Workflows

### 5.1 The end-to-end journey (12 steps)

| # | Step | What the user does | What the system does | Data written |
|---|---|---|---|---|
| 1 | Registration | Signs in with an email one-time code or Google Sign-In (identity scopes only). Accepts the privacy notice | Creates the user. Records consent for each purpose (core service is required; reminder emails and future AI explanations are optional) | `users`, `user_consents` |
| 2 | Add existing cards | Searches "HDFC Regalia Gold" and picks the exact variant (the network is shown). Optionally gives a statement day and anniversary month | Links the user to `card_products`. **No card number is collected** | `user_cards` |
| 3 | Describe the purchase | Enters merchant (autocomplete), amount, optional product name, date (default today), payment mode(s). Optionally pastes a URL (only the domain is used in the MVP) and any offers seen at checkout | Resolves merchant → channel → likely MCCs and category | `purchase_scenarios` |
| 4 | Compare cards | Selects which of their cards to compare (all are selected by default) | For each card × payment mode × compatible offer set: loads the rule version valid on the purchase date and evaluates offers, earn rules, caps, exclusions, fees and valuation | `purchase_results`, `calculation_traces` |
| 5 | Receive the recommendation | Sees three rankings (lowest payable, highest reward value, lowest effective cost), the assumptions, and any decision-critical question ("Are you an Amazon Prime member? This changes the best card.") | Runs a sensitivity check: does flipping any unknown fact change the winner? | (results above) |
| 6 | Buy independently | Pays on the merchant's site with the chosen card | Nothing. We never touch payments | None |
| 7 | Record the purchase | Taps "I bought this with Card C", confirming or editing the charged amount, the date and any discount actually received | Creates the transaction, linked to the scenario result | `user_transactions` |
| 8 | Calculate expected rewards | Nothing | Re-evaluates with the actual facts and the rule version valid on the **transaction date**. Allocates cap use in posting order. Computes the expected posting window | `reward_predictions`, `calculation_traces` |
| 9 | Record actual rewards | Gets a reminder near the expected posting date. Enters the credited points or cashback for the transaction, or the statement total | Stores the actual rewards with what kind of evidence backs them | `actual_rewards`, `statement_reward_summaries` |
| 10 | Verify | Reads the verification report and answers any follow-up question ("Did you spend about ₹48,400 or more at partner brands earlier this month?") | Reconciles: matched / explained / needs investigation / insufficient information / invalidated by refund / awaiting | `reward_reconciliations` |
| 11 | Portfolio insights | Opens Insights (monthly) | Aggregates recorded and declared spending by category and computes coverage against the user's cards. Reports how sufficient the data is | `portfolio_snapshots` |
| 12 | Card advice | Reads the Advisor inbox | Simulates candidate cards against the spend basis, net of fees and caps. Recommends one only if the net benefit is above the threshold. Otherwise says "no change needed" | `advisor_runs`, `card_recommendations` |

### 5.2 Workflow A: Purchase optimization

```mermaid
flowchart TD
    A["User enters merchant, amount, date, payment modes, optional offers"] --> B["Resolve merchant to channel, candidate MCCs and category"]
    B --> C["Load the user's selected cards"]
    C --> D{"For each card"}
    D --> E["Load rule version valid on purchase date"]
    E -->|none published| E2["Mark card UNSUPPORTED and explain"]
    E --> F["Find candidate offers: verified and user-asserted"]
    F --> G["Evaluate offer conditions with three-valued logic"]
    G --> H["Enumerate compatible offer sets for each payment mode"]
    H --> I["For each option: discount, fees, payable amount"]
    I --> J["Evaluate earn rules, exclusions, exclusive groups"]
    J --> K["Apply rounding, per-transaction caps, period caps"]
    K --> L["Value points with the user's valuation profile"]
    L --> M["Compute expected, worst-case and best-case results"]
    M --> N["Write immutable calculation trace"]
    N --> D
    D -->|all cards done| O["Rank three ways: payable, reward value, effective cost"]
    O --> P["Sensitivity check: does any unknown fact flip the winner?"]
    P -->|yes| Q["Attach decision-critical questions"]
    P -->|no| R["Return results"]
    Q --> R
    R --> S["UI shows rankings, money breakdown, assumptions, sources, freshness"]
```

**In plain language:** the user describes the purchase. For each card they hold, the engine looks up the rules that apply *on that date*. It checks which offers really apply and which can be combined. It works out what they pay at checkout, what they earn, and what that is worth in rupees. Some facts can't be known, such as the merchant code the bank will see or whether the user is a Prime member. For those, the engine calculates the expected case plus the best and worst cases. If one of those unknowns would change which card wins, the user is asked about it. Every step is saved as a trace that the screen can show.

### 5.3 Workflow B: Reward verification

```mermaid
sequenceDiagram
    actor U as User
    participant API as Backend API
    participant TX as Transaction service
    participant EN as Reward engine
    participant RC as Reconciliation engine
    participant DB as PostgreSQL
    U->>API: Record purchase (card, amount, date, scenario link)
    API->>TX: create_transaction
    TX->>DB: insert user_transactions
    TX->>EN: evaluate(rule version at transaction date, actual facts, cap usage in posting order)
    EN-->>TX: expected rewards, posting window, trace
    TX->>DB: insert reward_predictions + calculation_traces (immutable)
    Note over DB: Status AWAITING_REWARDS until the posting window ends
    U->>API: Enter actual rewards (per transaction or statement total)
    API->>RC: reconcile(transaction)
    RC->>DB: load prediction, actuals, adjustments, other transactions in the cap period
    RC->>EN: run hypotheses (base only, cap reached, exclusion, rounding, version boundary, EMI, refund)
    EN-->>RC: hypothesis values
    RC->>DB: insert reward_reconciliations (append-only)
    RC-->>U: Status, explanation, follow-up question or bank query template
```

**In plain language:** when the user says they bought something, the system recalculates what they *should* earn using the real amount and the rules in force on the purchase date, and locks that prediction. When the user later types what the bank credited, the system compares the two. If they differ, it tests specific explanations, such as a reached cap, an excluded category, a different rounding method, or a refund, using the same rules engine. It reports a status, and never says "the bank made an error". If it needs a fact only the user knows, it asks one question.

### 5.4 Workflow C: Card knowledge-base update

```mermaid
flowchart TD
    subgraph Intake
        A1["Analyst registers official URL or uploads bank document"] --> A2["Store document, hash, metadata, storage permission"]
        W1["Scheduled change check of registered official sources"] -->|content hash changed| A2
    end
    subgraph Drafting
        A2 --> B1["Extract text deterministically"]
        B1 --> B2{"AI assist enabled?"}
        B2 -->|yes, Phase 2+| B3["LLM proposes rule candidates with verbatim quotes and page numbers"]
        B3 --> B4["Validators: schema, quote present in document, numbers match quote, sanity ranges"]
        B2 -->|no| B5["Analyst enters rules in structured editor"]
        B4 --> B6["Draft rule version with citations"]
        B5 --> B6
    end
    subgraph Review
        B6 --> C1["Diff against current published version"]
        C1 --> C2["Reviewer, not the author, verifies every rule against the source"]
        C2 -->|reject| B6
        C2 -->|approve| C3["Golden-scenario regression run on draft"]
        C3 -->|fails| B6
        C3 --> C4["Publisher sets effective dates and publishes"]
    end
    subgraph Production
        C4 --> D1["New immutable version; previous version end-dated or superseded"]
        D1 --> D2["Audit log entry and cache invalidation"]
        D2 --> D3["Optimizer uses the version valid on each purchase date"]
    end
```

**In plain language:** someone on our team adds an official bank document, or our scheduler notices that a registered official page changed. A draft is created, either typed by the analyst or proposed by AI with exact quotes from the document. AI output is only a draft: automatic checks confirm that every quoted sentence really appears in the document, and then a *different* person checks every rule against the source. Before publishing, a set of known test purchases is re-run to catch mistakes. Publishing creates a new version with its own effective dates. Old versions are never edited, so a December purchase is always checked against December's rules.

### 5.5 Workflow D: AI card recommendation (Card Advisor)

```mermaid
flowchart TD
    A["Scheduled run monthly, or on material change in spend data"] --> B["Build spend basis: recorded transactions last 6-12 months + declared spend profile"]
    B --> C{"Data sufficient?"}
    C -->|no| C1["Report: not enough data; ask user to complete spend profile"]
    C -->|yes| D["Compute current portfolio value: best existing card per category, with caps"]
    D --> E["Select candidates: published cards not held, eligible by declared constraints"]
    E --> F["For each candidate: simulate re-allocation of spend, caps, fee waiver, joining fee, redemption realism"]
    F --> G["Net incremental annual benefit = new rewards - lost rewards on existing cards - fees not waived"]
    G --> H{"Best net benefit above threshold and confidence medium or high?"}
    H -->|no| I["Recommendation: NO_CHANGE with reasons"]
    H -->|yes| J{"Same card recommended within cooldown?"}
    J -->|yes| K["Suppress; keep existing recommendation"]
    J -->|no| L["Create ADD_CARD recommendation with official apply and T&C links"]
    I --> M["Template or AI-narrated summary from numbers only, numeric guard"]
    L --> M
    M --> N["Advisor inbox"]
```

**In plain language:** about once a month, the advisor looks at what the user spends and where, using purchases they recorded plus a short spending profile they filled in. It calculates what their current cards already earn on that spending. Then it replays the same spending on candidate cards, honestly accounting for caps, fees, fee waivers, and rewards the user would lose on existing cards. A card is suggested only if the yearly net gain clears a threshold and the data is good enough. Otherwise the answer is "your cards already cover you well". AI can write the summary, but the numbers come from the engine. Ranking never takes affiliate money into account.
