# Part 4: End-to-End Journeys and User-Flow Diagrams

Covers sections 11 (journeys A–F) and 12 (diagrams D1–D12). Screen IDs refer to [03-screen-specifications.md](03-screen-specifications.md).

**Diagram conventions:** rectangles = screens or user actions · diamonds = decisions · subgraphs = lanes (User, Frontend, Backend, Admin roles) · edge labels mark the success / failure branches.

---

## 11. End-to-End User Journeys

### Journey A: First-time user [MVP]

**Who:** P1 Aditya, who heard about CardMetric from a friend and is about to buy an iPhone.

| # | User action | Screen displayed | System response | Next screen |
|---|---|---|---|---|
| A1 | Opens the link on a phone | S01 Landing | Static page | n/a |
| A2 | Reads "What we never ask for", taps **Compare a purchase** | S06 (anonymous) | Catalogue card picker | n/a |
| A3 | Enters Amazon, ₹1,50,000. Searches and ticks Regalia Gold, SimplyCLICK, Amazon Pay ICICI | S06 | Merchant search, catalogue search | n/a |
| A4 | Taps **Compare** | S07 → S08 | Anonymous `POST /optimizations` | S08 |
| A5 | Sees two questions. Answers Prime = Yes | S08 | Re-run → Amazon Pay ICICI now wins (₹1,42,500) | S08 updated |
| A6 | Opens **Why this card?** | S09 | Trace loaded | S08 |
| A7 | Taps **Save this comparison** | S02 | IdP sign-up via Google | S03 |
| A8 | Agrees to the required purpose. Turns on reminders. Confirms 18+ | S03 | Registration + consent ledger | S04 |
| A9 | Confirms the three prefilled cards | S04 | Cards added. Anonymous comparison attached | S05 → saved comparison |
| A10 | Done. Buys on Amazon with Amazon Pay ICICI | n/a | n/a | n/a |

**Alternative paths:**
- A2′ signs up first (Path 2, Section 8.3).
- A5′ answers "Not sure": the banner collapses and results stay on the expected case with the assumption visible.
- A9′ unticks a card they don't actually hold.

**Error states:**
- Anonymous rate limit → "Sign in to continue".
- Sign-up code expired → resend.
- Registration failure → retry (idempotent).
- Card add failure → inline retry.
- **No data is lost**: the anonymous comparison is kept for 24 hours.

### Journey B: Returning user making a purchase [MVP]

**Who:** P3 Ravi, planning a ₹54,990 phone purchase at Croma (offline).

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| B1 | Opens the app (session valid) | S05 Home | Loads recent comparisons | n/a |
| B2 | Types "Croma" + ₹54,990 in the quick bar → Compare | S06 prefilled → S07 | Merchant Croma (channel: in-store) | S08 |
| B3 | Reads results. Card D's electronics bonus is **Low confidence** with a range ("depends on how the store's bank classifies the payment") | S08 | MCC evidence only "POSSIBLE" → UNKNOWN → expected excludes the bonus | n/a |
| B4 | Switches to **Best immediate price** | S08 | No verified Croma offers: "Seen one at the counter? Add it" | n/a |
| B5 | Adds the offer the salesperson mentioned: "10% up to ₹3,000 on HDFC cards, min ₹40,000, full payment" | S06 offer sheet → S08 | Private unverified offer. Re-run → Regalia Gold now best: "Includes an offer you entered (not verified)" | n/a |
| B6 | Opens **Why this card?** → sees the offer marked unverified and the rule sources | S09 | n/a | S08 |
| B7 | Changes the price to ₹52,990 after a store discount → **Edit purchase** | S08 sheet | Re-run, linked | S08 |
| B8 | Pays at the store | n/a | n/a | n/a |
| B9 | [P2] Taps **I bought this** → confirms the card and the amount | S15 → S16 | Prediction saved | S16 |

**Alternatives:**
- No cards selected → "Add the cards you hold".
- Results practically equal → "No clear winner".
- The user's own offer expired → it is ignored, with a note.

**Errors:**
- Calculation timeout → retry, inputs kept.
- Card temporarily unavailable → shown under Not ranked.

### Journey C: User verifying rewards [P2]

**Who:** P2 Meera, checking December's Myntra purchase on Regalia Gold.

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| C1 | Gets the reminder email "Rewards for your Myntra purchase should have arrived" → taps the link | Sign-in if needed → S18 | Deep link to the purchase | n/a |
| C2 | Reviews expected rewards: 400 points (80 + 320), rules v5 | S18 | n/a | n/a |
| C3 | Taps **Enter rewards received** → 250, credited 16 Jan, no refund | S19 | `POST …/actual-rewards` → reconciliation | S20 |
| C4 | Reads "Need one more detail" + the cap question | S20 | Hypotheses tested. One fits (cap) and needs her answer | n/a |
| C5a | Answers **Yes** (a Nykaa purchase she didn't record) | S20 | Re-run → **Difference explained** (cap reached, confirmed) | Suggests recording that purchase |
| C5b | Answers **No** | S20 | **Difference requiring investigation** + bank query template | Copies the template, contacts HDFC |
| C6 | (b, later) HDFC credits 150 more points → enters them | S19 → S20 | Re-run → **Matched** | n/a |

**Alternatives:**
- Only knows the statement total → S21 group check.
- Enters too early → "Bonus may still arrive by 15 Jan".
- Typed 25 instead of 250 → edit the entry → re-check.
- Purchase refunded → S22 → "Refunded: no rewards expected".

**Errors:**
- Save failure → retry (idempotent, no duplicates).
- Re-check failure → the previous verdict stays.

### Journey D: User seeking a better card portfolio [P3]

**Who:** P1 Aditya after 6 months of use, with frequent travel bookings.

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| D1 | Sees "Your monthly insight is ready" on Home | S05 | n/a | S23 |
| D2 | Reads coverage: travel is "Weak coverage". Missed benefits: "₹1,240 more on 6 purchases with cards you hold" | S23 | Snapshot for 6 months, sufficiency Medium | n/a |
| D3 | Opens Card Advisor | S25 | Latest verdict: "A travel card could add about ₹6,200 a year" | S26 |
| D4 | Reviews the breakdown, compares existing vs suggested by category, checks the annual fee and waiver, reads the issuer's eligibility criteria | S26 | n/a | n/a |
| D5a | **Saves** it to think about | S26 | SAVED | S25 |
| D5b | **Dismisses**: "Don't want more credit" | S26 | DISMISSED + 90-day cooldown | S25 |
| D5c | Taps **Opens the bank's website** → interstitial → official page in a new tab. Later taps **Mark as applied** | S26 | ACTED | S25 |

**Alternatives:**
- Verdict is "You're well covered" → no action needed.
- Not enough data → "Add your spending profile" (S24).
- Candidate rules stale → the candidate is excluded.

**Errors:**
- Load failure → retry.
- Official link missing → T&C only.

### Journey E: User uploads a receipt [P4]

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| E1 | Rewards → + → **Upload receipt** (first time) | Consent sheet | Turn on receipt reading | S27 |
| E2 | Takes a photo of the Croma bill | S27 | Client check: type and size | S28 |
| E3 | Waits ~10 s | S28 | Upload → scan → re-encode → extraction | S29 |
| E4 | Sees Shop Croma ✓, Total ₹54,990 ✓, Date ⚠ (low confidence) | S29 | Fields editable | n/a |
| E5 | Fixes the date. **Chooses the card paid with** (required, no default) | S29 | n/a | n/a |
| E6 | Taps **Save purchase** | S29 → S16 | `POST /transactions` (source receipt). Image deleted | S16 |

**Errors and alternatives:**
- Unsupported type or too large → pick again.
- Not a receipt → retake or enter manually.
- Unreadable → enter manually with whatever was extracted.
- Several totals → choose one.
- Timeout → retry / manual.
- Duplicate → view the existing purchase.
- Consent off → Settings.

### Journey F: Administrator updates card rules [Admin]

**Who:** P4 analyst Priya and P5 reviewer Kabir. HDFC has published a Regalia Gold change effective 15 May 2026.

| # | Actor action | Screen | System response | Next |
|---|---|---|---|---|
| F1 | System detects that a registered source changed | A02 Work queues | Weekly check: the normalised text hash differs → new document stored + text diff → queue item "Regalia Gold T&C changed" | n/a |
| F2 | Priya opens the item and reads the diff | A04 | Highlights the earning-rate change | n/a |
| F3 | Starts an AI extraction (or edits manually) | A04 → A05 | Extraction job: candidates with quotes, checks, triage | A05 |
| F4 | Accepts the GREEN base-rate candidate (5 per ₹200, quote verified). Edits an AMBER cap candidate and records her interpretation. Rejects one RED candidate | A05 | Accepted items become a DRAFT v5 with citations | A06 |
| F5 | Completes the draft: eligibility text, terms we don't model. **Submit for review** | A06 | Validation passes | Queue for reviewers |
| F6 | Kabir opens it: field diff, citations, impact report ("Reference scenario F18: 400 → 375. 1,240 users hold this card. 312 open predictions in the new period") | A07 | Reference scenarios run against the draft | n/a |
| F7 | Kabir approves (Priya couldn't: the button is disabled for the author) | A07 | Maker-checker recorded | A08 |
| F8 | A publisher sets **valid from 15 May 2026** and closes v4 on that date. Step-up re-authentication | A08 | Publish: immutable v5. Audit entry. Caches refreshed | n/a |
| F9 | n/a | (user side) | Holders see "Regalia Gold rules changed" on Home. Comparisons dated on or after 15 May use v5. Earlier purchases keep v4 | n/a |

**Alternatives:**
- The source can't be verified (no official document) → it stays in DRAFT with a note, nothing is published, and the card keeps its current version with a "verification pending" note.
- Conflicting values on the official page → the lower value is used, plus an analyst task.
- Late discovery → valid-from in the past. Affected users see "Rules corrected" on their purchases.

**Errors:**
- Overlapping validity → 409 explained.
- Missing citations → blocked.
- Reference scenario mismatch → reviewer acknowledgement required.
- Extraction failed → manual entry.

---

## 12. Mermaid User-Flow Diagrams

### D1: Complete application user journey

```mermaid
flowchart LR
    subgraph DISCOVER["Discover and set up"]
        A1["Landing page"] --> A2{"Try first or sign up?"}
        A2 -->|try first| A3["Anonymous comparison"]
        A2 -->|sign up| A4["Sign in: email code or Google"]
        A3 -->|save results| A4
        A4 --> A5["Privacy and consent"]
        A5 --> A6["Add my cards"]
    end
    subgraph PREDICT["PREDICT: before payment"]
        B1["Home"] --> B2["Smart Purchase form"]
        B2 --> B3["Results: three rankings"]
        B3 --> B4{"Question that changes the winner?"}
        B4 -->|yes| B5["Answer question"]
        B5 --> B3
        B4 -->|no| B6["Why this card and Points value"]
    end
    subgraph OUTSIDE["Outside CardMetric"]
        C1["User pays on the merchant site"]
    end
    subgraph VERIFY["VERIFY: after rewards - P2"]
        V1["Record purchase"] --> V2["Expected rewards locked"]
        V2 --> V3["Reminder near expected date"]
        V3 --> V4["Enter actual rewards"]
        V4 --> V5["Reward check verdict"]
    end
    subgraph OPTIMIZE["OPTIMIZE: over time - P3"]
        O1["Insights: coverage and missed benefits"] --> O2["Card Advisor: suggestion or no change"]
    end
    A6 --> B1
    B6 --> C1
    C1 --> V1
    V5 --> O1
    O2 -->|next purchase| B2
```

### D2: First-time user onboarding

```mermaid
flowchart TD
    S1["Landing page"] --> D1{"Chooses Compare or Sign in?"}
    D1 -->|Compare| S2["Anonymous Smart Purchase with catalogue cards"]
    S2 --> S3["Results"]
    S3 --> D2{"Save results?"}
    D2 -->|no| X1["Leaves; data purged after 24 hours"]
    D2 -->|yes| S4["Sign in or sign up"]
    D1 -->|Sign in| S4
    S4 --> D3{"Code or Google OK?"}
    D3 -->|failure| E1["Error: wrong or expired code, retry or resend"]
    E1 --> S4
    D3 -->|success| D4{"Already registered?"}
    D4 -->|yes| H["Home"]
    D4 -->|no| S5["Privacy and consent: required purpose and 18+, optional toggles off"]
    S5 --> D5{"Required consent and 18+ given?"}
    D5 -->|no| E2["Cannot continue; option to sign out"]
    D5 -->|yes| S6["Your cards: prefilled from comparison if any"]
    S6 --> D6{"Adds cards or skips?"}
    D6 -->|adds| S7["Cards added; rules loaded"]
    D6 -->|skips| H2["Home with Add your cards prompt"]
    S7 --> H
    H --> F["First comparison or saved comparison"]
```

### D3: Personalized card selection

```mermaid
flowchart TD
    A["My Cards or Add card entry"] --> B["Search by bank or card name"]
    B --> C{"Results found?"}
    C -->|no| C1["No match: browse by bank or Request this card"]
    C -->|yes| D["Choose card family"]
    D --> E["Choose variant by network"]
    E --> F["Preview: earning, exclusions, fees, verified date"]
    F --> G{"Rules supported?"}
    G -->|no| G1["Add disabled: Request this card"]
    G -->|stale or retired| G2["Warning shown: add anyway or cancel"]
    G -->|yes| H{"Already in my cards?"}
    G2 --> H
    H -->|yes| H1["Already added: view card or I hold two"]
    H -->|no| I["Add to my cards with nickname"]
    I --> J{"Save succeeded?"}
    J -->|no| J1["Inline error: retry"]
    J -->|yes| K["Toast: added, rules verified date"]
    K --> L{"Add another?"}
    L -->|yes| B
    L -->|no| M["Return to origin: My Cards or Compare form"]
```

### D4: Purchase optimization

```mermaid
flowchart TD
    subgraph USER["User"]
        U1["Opens Compare"]
        U2["Enters shop, price, optional link and product"]
        U3["Reviews cards and payment type"]
        U4["Taps Compare"]
        U5["Reads results and answers questions"]
        U6["Opens Why this card"]
    end
    subgraph FE["Frontend"]
        F1{"Link pasted?"}
        F2{"Domain recognised?"}
        F3["Prefill shop; ask for price"]
        F4["Ask user to choose shop"]
        F5{"Any cards selected?"}
        F6["Show Add cards prompt"]
        F7["Show calculating state"]
        F8["Render banner, tabs, option cards, not-ranked list"]
    end
    subgraph BE["Backend"]
        B1["Resolve merchant, category, MCC evidence"]
        B2["Load rule version valid on purchase date per card"]
        B3["Find verified and user-entered offers"]
        B4["Evaluate offers, fees, earn rules, caps, exclusions"]
        B5["Value points with user profile"]
        B6["Rank three ways, compute confidence"]
        B7{"Unknown fact flips winner?"}
        B8["Attach decision-critical questions"]
        B9["Save comparison and traces"]
    end
    U1 --> U2 --> F1
    F1 -->|yes| F2
    F1 -->|no| U3
    F2 -->|yes| F3 --> U3
    F2 -->|no| F4 --> U3
    U3 --> F5
    F5 -->|no| F6
    F5 -->|yes| U4 --> F7 --> B1
    B1 --> B2 --> B3 --> B4 --> B5 --> B6 --> B7
    B7 -->|yes| B8 --> B9
    B7 -->|no| B9
    B9 -->|success| F8 --> U5
    B9 -->|failure| F7
    U5 -->|answers question| B4
    U5 --> U6
```

### D5: Reward valuation

```mermaid
flowchart TD
    A["Taps points value on a result or card details"] --> B["Points value sheet"]
    B --> C["Load redemption options from the rule version used"]
    C --> D{"Any method available?"}
    D -->|no| D1["Value 0, confidence Low, explanation"]
    D -->|yes| E["Compute net value per method: rate, fees, minimums, caps"]
    E --> F{"Conflicting or up-to values?"}
    F -->|yes| F1["Use lower value; show note"]
    F -->|no| G["Mark method used by current profile"]
    F1 --> G
    G --> H{"User changes method?"}
    H -->|no| I["Close sheet"]
    H -->|yes| J["Choose profile or a single method"]
    J --> K{"Save succeeded?"}
    K -->|no| K1["Keep old method; retry"]
    K -->|yes| L["Re-run comparison; results updated"]
```

### D6: Transaction recording

```mermaid
flowchart TD
    A{"Entry point"} -->|I bought this| B["Record purchase prefilled from result"]
    A -->|Record purchase| C["Empty record form"]
    A -->|Upload receipt - P4| R["Receipt flow D10"]
    B --> D["Confirm card actually used"]
    C --> D
    R --> D
    D --> E["Confirm amount, date, payment type, offer received"]
    E --> F{"Valid input?"}
    F -->|no| F1["Inline errors"]
    F1 --> E
    F -->|yes| G{"Possible duplicate?"}
    G -->|yes| G1["Ask: save anyway or view existing"]
    G1 -->|view| X["Existing purchase"]
    G1 -->|save| H["Save with idempotency key"]
    G -->|no| H
    H --> I{"Saved?"}
    I -->|no| I1["Not saved yet: retry safely"]
    I -->|yes| J["Expected rewards from rules on purchase date"]
    J --> K{"Rules exist for that date?"}
    K -->|no| K1["Saved; expected rewards cannot be calculated"]
    K -->|yes| L["Purchase saved screen with expected date and reminder toggle"]
    L --> M["Purchase appears in Rewards with Awaiting status"]
```

### D7: Expected-versus-actual reward reconciliation

```mermaid
flowchart TD
    A["Purchase detail"] --> B{"Refunded in full?"}
    B -->|yes| B1["Refunded: no rewards expected"]
    B -->|no| C{"Actual rewards entered?"}
    C -->|no| C1{"Past expected date?"}
    C1 -->|no| C2["Awaiting rewards"]
    C1 -->|yes| C3["Rewards due: did they arrive?"]
    C -->|yes| D{"Within tolerance of expected?"}
    D -->|yes| D1["Matched"]
    D -->|no| E{"Bonus still within posting window?"}
    E -->|yes| E1["Awaiting: bonus may still arrive"]
    E -->|no| F["Test hypotheses with rules engine"]
    F --> G{"How many hypotheses fit?"}
    G -->|one, premise known| G1["Difference explained"]
    G -->|one, premise askable| G2["Need more information: ask one question"]
    G -->|several| G3["Need more information: questions to tell them apart"]
    G -->|none| H{"Facts complete and window passed?"}
    H -->|yes| H1["Difference requiring investigation: bank query template"]
    H -->|no| H2["Need more information: missing facts"]
    G2 --> Q{"User answer"}
    Q -->|yes| G1
    Q -->|no| H1
    Q -->|not sure| G2
    H1 -->|bank credits later| D1
```

### D8: Portfolio analysis

```mermaid
flowchart TD
    A["Insights tab"] --> B["Load snapshot for selected period"]
    B --> C{"Enough data?"}
    C -->|no| C1["Not enough information: add spending profile or record purchases"]
    C1 --> P["Spending profile sheet"]
    P --> B
    C -->|yes| D["Show data basis banner and sufficiency label"]
    D --> E["Category coverage with best held card and yearly gap"]
    D --> F["Missed benefits on cards already held"]
    D --> G["Card usage and overlaps"]
    F --> F1{"Opens an item?"}
    F1 -->|yes| F2["Comparison for that purchase using rules on its date"]
    E --> E1{"Weak coverage found?"}
    E1 -->|yes| E2["Link to Card Advisor"]
    E1 -->|no| E3["Well covered message"]
```

### D9: AI Card Fit Advisor

```mermaid
flowchart TD
    A["Monthly advisor run"] --> B{"Enough spend data?"}
    B -->|no| B1["Inbox: not enough information yet"]
    B -->|yes| C["Value current cards on spend basis"]
    C --> D["Simulate candidate cards with fresh verified rules"]
    D --> E["Net benefit = new rewards - lost rewards - unwaived fees"]
    E --> F{"Above threshold with medium or high confidence?"}
    F -->|no| G["Verdict: You are well covered"]
    F -->|yes| H{"Same card dismissed within 90 days?"}
    H -->|yes| G
    H -->|no| I["Verdict: card suggestion with breakdown"]
    I --> J["User opens suggestion detail"]
    J --> K{"User action"}
    K -->|save| K1["Saved"]
    K -->|dismiss with reason| K2["Dismissed; 90-day cooldown"]
    K -->|official link| K3["Interstitial then bank website"]
    K3 --> K4["Optional: mark as applied"]
```

### D10: Receipt OCR

```mermaid
flowchart TD
    A["Upload receipt"] --> B{"Receipt reading consent on?"}
    B -->|no| B1["Consent sheet"]
    B1 -->|declines| B2["Enter manually instead"]
    B1 -->|accepts| C
    B -->|yes| C["Take photo or choose file"]
    C --> D{"Type and size valid?"}
    D -->|no| D1["Error: supported types and 10 MB limit"]
    D1 --> C
    D -->|yes| E["Reading receipt: upload, scan, re-encode, extract"]
    E --> F{"Result"}
    F -->|not a receipt| F1["Retake or enter manually"]
    F -->|unreadable or timeout| F2["Enter manually with partial fields"]
    F -->|fields extracted| G["Check details: editable fields, low confidence highlighted"]
    F2 --> G
    G --> H["User selects card used: required, no default"]
    H --> I{"Possible duplicate?"}
    I -->|yes| I1["View existing or save anyway"]
    I -->|no| J["Save purchase"]
    I1 -->|save| J
    J --> K["Image deleted unless kept; purchase saved screen"]
```

### D11: Administrator card-rule verification

```mermaid
flowchart TD
    subgraph SYS["System"]
        S1["Scheduled check of registered official sources"]
        S2{"Normalised content changed?"}
        S3["Store document and text diff; create queue item"]
        S4["Validators: schema, quote found, numbers in quote"]
        S5["Reference scenarios and impact report"]
        S6["Publish immutable version; audit log; notify holders"]
    end
    subgraph ANALYST["Analyst - maker"]
        A0["Upload official document manually"]
        A1["Review diff in document viewer"]
        A2{"Use AI extraction?"}
        A3["Review candidates: accept, edit, reject"]
        A4["Enter rules manually with citations"]
        A5["Complete draft and submit"]
    end
    subgraph REVIEWER["Reviewer - checker"]
        R1["Check each rule against the source"]
        R2{"Approve?"}
    end
    subgraph PUBLISHER["Publisher"]
        P1["Set validity dates; step-up sign-in"]
        P2{"Publish checks pass?"}
    end
    S1 --> S2
    S2 -->|no| S1
    S2 -->|yes| S3
    A0 --> S3
    S3 --> A1 --> A2
    A2 -->|yes| S4 --> A3 --> A5
    A2 -->|no| A4 --> A5
    A5 --> S5 --> R1 --> R2
    R2 -->|reject with reason| A1
    R2 -->|approve| P1 --> P2
    P2 -->|overlap or missing citation| A1
    P2 -->|pass| S6
```

### D12: Overall navigation and sitemap

```mermaid
flowchart TD
    ROOT["CardMetric"] --> PUB["Public"]
    ROOT --> APP["App - signed in"]
    ROOT --> ADM["Admin - separate sign-in with MFA"]
    PUB --> P1["Landing"]
    PUB --> P2["How it works"]
    PUB --> P3["Supported cards and public card pages"]
    PUB --> P4["Anonymous comparison"]
    PUB --> P5["Sign in"]
    APP --> H["Home - primary"]
    APP --> C["Compare - primary"]
    APP --> R["Rewards - primary from P2"]
    APP --> I["Insights - primary from P3"]
    APP --> Y["You menu"]
    C --> C1["Results"]
    C1 --> C2["Why this card panel"]
    C1 --> C3["Points value sheet"]
    C --> C4["Comparison history"]
    R --> R1["Purchases"]
    R --> R2["Reward checks queue"]
    R1 --> R3["Purchase detail"]
    R3 --> R4["Enter rewards and reward check"]
    R1 --> R5["Record purchase and receipt upload - P4"]
    I --> I1["Portfolio"]
    I --> I2["Card Advisor"]
    I2 --> I3["Suggestion detail"]
    Y --> Y1["My Cards"]
    Y1 --> Y2["Add card and card details"]
    Y --> Y3["Settings and Privacy"]
    ADM --> AD1["Work queues"]
    ADM --> AD2["Sources and documents"]
    ADM --> AD3["Rule editor, review, publish"]
    ADM --> AD4["Offers, merchants, reference scenarios, feedback, audit"]
```
