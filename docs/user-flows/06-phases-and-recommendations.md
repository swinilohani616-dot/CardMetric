# Part 6: MVP Flow, Future Flows, UX Recommendations, Final Recommended UX

Covers sections 16–19.

**Phase mapping to the architecture roadmap ([§22](../architecture/16-roadmap.md)):**

| UX stage (this document) | Architecture phase |
|---|---|
| **MVP**: Core Purchase Intelligence | Phase 1 Foundation + Phase 2 Core intelligence |
| **P2**: Reward Verification | Phase 3 |
| **P3**: Personalisation | Phase 4 |
| **P4**: Advanced Input Methods | Phase 5 |

---

## 16. MVP User Flow: Core Purchase Intelligence

### 16.1 What the MVP includes

| Area | Screens | Notes |
|---|---|---|
| Public and onboarding | S01 Landing, S02 Sign in, S03 Privacy & consent, S04 Your cards, S32 Public card pages | Anonymous comparison included |
| Predict | S05 Home (MVP version), S06 Compare, S07 Calculating, S08 Results, S09 Why this card?, S10 Points value, S11 History | Full-payment comparisons. No-cost EMI where the card's EMI terms are modelled |
| Cards | S12 My Cards, S13 Add card, S14 Card details | Version history visible |
| Account | S30 Settings & Privacy, S31 Delete account | Consents, valuation, details that affect rewards, export, deletion, grievance |
| Admin | A01–A04, A06–A11 (A05 AI extraction optional, at the end of the stage) | Manual rule entry is the default |

**Navigation:** bottom bar **Home · Compare · You** (desktop sidebar: the same, plus a "Compare a purchase" button).

### 16.2 MVP flow

```mermaid
flowchart LR
    L["Landing"] --> AC["Anonymous comparison"]
    L --> SI["Sign in"]
    AC -->|save| SI
    SI --> CO["Privacy and consent"]
    CO --> YC["Your cards"]
    YC --> HO["Home"]
    HO --> CP["Compare form"]
    CP --> RE["Results: three rankings"]
    RE --> WH["Why this card panel"]
    RE --> PV["Points value sheet"]
    RE -->|answer question or edit| RE
    HO --> MC["My Cards"]
    MC --> CD["Card details and version history"]
    HO --> ST["Settings and Privacy"]
```

| User action | Backend interaction (architecture §12) | Dependencies | Completion criteria |
|---|---|---|---|
| Sign up + consent | IdP, `POST /me/registration` | Privacy notice v1 approved by counsel | Consent ledger records each purpose. 18+ enforced |
| Add cards | `GET /catalog/cards`, `POST /me/cards` | ≥ 10 cards published with citations + reference scenarios | Users can add any supported variant in ≤ 4 taps |
| Compare | `POST /optimizations`, `/answers`, `…/trace` | Rules engine, offers, valuation, ranking, sensitivity | Worked example F19/F20 (architecture §20) reproduced in the UI. Every option shows sources, verified date, confidence |
| Points value | `PUT /me/valuation-preferences` | Redemption options per card | Changing the method re-runs results |
| Card details | `GET /catalog/cards/{slug}` | Version history | Rule changes visible with dates |
| Privacy controls | `/me/consents`, `/me/exports`, `/me/deletion-requests` | Deletion + retention design (counsel) | Export and deletion work end to end |

### 16.3 Recommendation: an "I bought this" bridge in the MVP (your decision)

Your staging puts all purchase recording in P2. The architecture recommended including verification before launch, because whether users will close the loop is the product's riskiest assumption. A middle path:

| Option | What ships in the MVP | Pros | Cons |
|---|---|---|---|
| **A. Strict staging** (as briefed) | No recording at all | Smallest MVP. Clear scope | P2 starts with no purchase history to verify. The key hypothesis can't be measured until P2 |
| **B. Bridge (recommended)** | "I bought this" on results → S15 (prefilled, card confirmation) → S16 with expected rewards. A simple **Saved purchases** list under Home. **No actual-reward entry and no reward checks** (clearly "coming soon" on the purchase only, never a nav tab) | Measures intent to record from day one. P2 launches with real history | About 2 extra screens. Must avoid implying that verification exists |
| C. Ship P2 with the MVP | Everything in P2 | Tests the full loop at launch | Longer time to launch (architecture: ~6 extra weeks) |

If you choose B, the saved purchases carry their expected rewards (locked, with the rule version), so they can be verified the day P2 ships.

---

## 17. Future Development User Flows

### 17.1 P2: Reward Verification

| Aspect | Specification |
|---|---|
| Screens | S15 Record purchase, S16 Purchase saved, S17 Rewards hub, S18 Purchase detail, S19 Enter rewards, S20 Reward check, S21 Statement total, S22 Refund. Home gains "Rewards needing you" |
| User actions | Record (from result or manually) → reminder → enter actual rewards → read the verdict → answer a question / copy the bank query → refunds, edits, statement totals |
| Navigation | Bottom bar adds **Rewards** (Home · Compare · Rewards · You). A badge counts only items that need the user's input |
| Backend | `/transactions`, `/adjustments`, `/predictions`, `/actual-rewards`, `/reconciliation`, `/reconciliations/{id}/answers`, `/statement-rewards`, `/verification/queue`. Reminder job (consent-gated) |
| Dependencies | Reconciliation engine + hypothesis library. Reminder emails. Consent purpose REWARD_REMINDERS. Counsel sign-off on retention/deletion |
| Completion criteria | Journey C runs end to end, including Yes/No branches. Statuses match architecture §15. Edits and refunds re-run checks. No status ever says "bank error". Reward checks R1–R11 (architecture §20.5) visible in the UI |

### 17.2 P3: Personalisation

| Aspect | Specification |
|---|---|
| Screens | S23 Portfolio, S24 Spending profile, S25 Advisor inbox, S26 Suggestion detail. Home gains "Latest insight". Optional AI-written summaries in S09 / S23 (labelled, toggle) |
| User actions | Review coverage and missed benefits → adjust the spending profile → open the advisor verdict → save / dismiss / visit the official site |
| Navigation | Bottom bar adds **Insights** (Home · Compare · Rewards · Insights · You). Card Advisor is a tab inside Insights |
| Backend | `/portfolio/insights`, `/me/spend-profile`, `/advisor/recommendations`, `/feedback`. Monthly advisor job. Narration under the numeric guard (consent AI_NARRATION) |
| Dependencies | Several months of recorded data. Catalogue large enough to have meaningful candidates (~50 cards). Eligibility text per card. Notification preferences |
| Personalised notifications | Opt-in only: monthly digest ("Your insight is ready"), rule changes affecting your cards, reward reminders. **Never** "spend more" nudges. **Never** a push just to promote a new card |
| Completion criteria | Data-basis banner on every insight. NO_CHANGE is a normal verdict. At most one active suggestion. Fees and lost rewards always subtracted. Dismissal cooldown works |

### 17.3 P4: Advanced Input Methods

| Capability | User flow | Gate before building |
|---|---|---|
| **Receipt OCR** | Feature 10 (S27–S29) | Consent purpose. Upload hardening. Delete-after-reading. User confirms every field. Card always chosen by the user |
| **Supported shopping-URL analysis** | Link → shop recognised → *(only if an authorised source exists)* product and price prefilled with "Price from {source} at {time}, please confirm" | Authorised API under its terms (e.g. Amazon's Creators API eligibility). No scraping. Counsel review. Disclosure if affiliate links are involved |
| **Additional merchant information sources** | More verified offers appear in Results with source and expiry | Licensed or partnership data only |
| **Paste a bank alert** (SMS or email text pasted by the user) | Rewards → + → "Paste an alert" → parsed fields → confirm card → save | Parsing per issuer template. Raw text not stored |
| **Optional authorised data integrations** (e.g. email import, statement upload, bank or aggregator data) | Separate opt-in screen per integration: what is read, why, how to revoke, retention. Imported items always land as **drafts for the user to confirm** | Architecture §18.13: Gmail needs restricted-scope verification + annual security assessment. Account Aggregator data is limited to regulated entities, and credit-card data isn't currently a listed type. **Legal and security review first** |

**Rule:** a future flow never appears in the UI before it ships. That means no disabled tabs and no fake buttons. At most there is one line of copy in a relevant place.

---

## 18. UX Recommendations

### 18.1 Trust and honesty

1. **Show your work.** Every number has a "Why" one tap away, and every rule shows its source and verified date.
2. **Separate the three numbers.** Never show one "savings" headline. Use "Best immediate price", "Highest reward value" and "Lowest estimated effective cost".
3. **Say "estimate" and "about"** for valued points. Say "expected" for predictions. Never "guaranteed".
4. **Confidence in words, not percentages:** High / Medium / Low, each with a one-line reason.
5. **Never accuse the bank.** The strongest wording is "Our model of the published terms doesn't explain this difference."
6. **Disclose commercial relationships** if any ever exist. While none exist, say so where it matters (the advisor interstitial).

### 18.2 Clarity without jargon

- The first time a term appears, add an inline tooltip (MCC, effective cost, cap, posting).
- Use money in Indian grouping (₹1,45,000), and round to whole rupees in lists, with the exact value in Why.
- Dates like "15 Jan 2027". Relative dates only for recent items ("2 days ago").
- Short labels on buttons: "Compare", "I bought this", "Enter rewards received", "Save purchase".

### 18.3 Speed

- Compare from Home in one step (the quick bar). Results in under 1 s typically. Skeletons, not spinners.
- Remember choices: the last payment type, and facts the user agreed to save. Never remember amounts between comparisons.
- Ask only decision-critical questions, and at most three.

### 18.4 Responsible design (no dark patterns)

| Don't | Do |
|---|---|
| Urgency ("offer ends in 2h!") on results | Show the offer's end date plainly |
| "Spend ₹X more to unlock a milestone" | Describe milestones factually in card details only |
| Pre-ticked optional consents | All optional toggles off by default |
| Pushing new cards | At most one active suggestion, monthly, often "no change" |
| Hiding fees or lost rewards in advisor maths | A breakdown that is always visible |
| Red alarm colours for "difference requiring investigation" | Amber, with neutral wording |
| Confirm-shaming ("No, I don't want to save money") | Neutral choices ("Not now") |

These align with India's consumer-protection guidance on dark patterns and misleading claims (architecture [§18.12](../architecture/12-security-privacy.md)). Counsel reviews the final copy.

### 18.5 Accessibility and inclusiveness

- WCAG 2.2 AA. Tap targets ≥ 44 px. Status never shown by colour alone (icon + text).
- Screen readers read amounts as words ("rupees one lakh forty-five thousand"). Range bars have text equivalents.
- Works on low-end Android phones and slow 4G (initial load ≤ 2.5 s target). No heavy animation.
- English first. Copy kept in message files so Hindi and regional languages can follow (P3+).

### 18.6 Notification policy

| Notification | Default | Channel | Frequency cap |
|---|---|---|---|
| Rewards should have arrived [P2] | Off (asked at first record) | Email / in-app | Once per purchase, plus one reminder |
| Rules changed on a card you hold | In-app on. Email off | In-app / email | As it happens |
| Monthly insight digest [P3] | Off | Email | Monthly |
| Card Advisor suggestion | In-app only (inbox) | In-app | Monthly at most |
| Marketing / product news | Off | Email | Monthly at most |

### 18.7 Design-system notes

- Status tokens: success (green) for Matched only. Info (blue) for Explained. Warning (amber) for due, need information and investigation. Neutral (grey) for refunded / awaiting.
- Confidence badge: High ●●● / Medium ●●○ / Low ●○○, with a text label.
- Money component: takes the API decimal string and formats it. It **never** calculates.
- Cards are shown as **text chips**, not card images (no wallet look, no logos without permission).

### 18.8 Privacy-safe product analytics (to measure Section 3 goals)

| Event | Properties (no amounts, no merchants, no free text) |
|---|---|
| `comparison_completed` | number of cards, confidence mix, number of questions shown, time to result |
| `question_answered` | fact type, answer type (yes / no / not sure) |
| `why_opened` | depth reached (L3 / L4) |
| `purchase_recorded` [P2] | source (result / manual / receipt) |
| `actual_rewards_entered` [P2] | days after the purchase |
| `reward_check_status` [P2] | status, cause code |
| `advisor_action` [P3] | saved / dismissed (reason) / applied |

Events are pseudonymous, sent only under the core-service purpose, and aggregated for dashboards. [Legal review] on whether a separate analytics consent is needed.

---

## 19. Final Recommended User Experience

### 19.1 The experience in one paragraph

CardMetric opens on a single question, **"What are you about to buy?"** A returning user types the shop and price on Home and, in under a second, sees their own cards ranked three ways. They're asked only about the details that would change the winner, and every number has a "Why" with the official source and the date it was verified. After buying elsewhere, one tap records the purchase and locks the expected rewards. When the rewards should have arrived, CardMetric asks what was credited and returns a calm, specific verdict: matched, explained, one more detail needed, or a difference worth asking the bank about, with the message already written. Each month, Insights shows how well the cards already held cover the user's real spending and where another *held* card would have done better. Only occasionally does the advisor suggest a new card, and it is equally willing to say "you're well covered".

### 19.2 Golden paths (the flows to wireframe first)

| Order | Flow | Screens |
|---|---|---|
| 1 | Compare and decide | S05 → S06 → S07 → S08 → S09 / S10 |
| 2 | First-time setup | S01 → S06 (anonymous) → S08 → S02 → S03 → S04 → S05 |
| 3 | Add a card | S12 → S13 → S14 |
| 4 | Record and verify [P2] | S08 → S15 → S16 → S18 → S19 → S20 |
| 5 | Optimize [P3] | S23 → S25 → S26 |
| 6 | Admin publish | A02 → A04 → A05/A06 → A07 → A08 |

### 19.3 The ten UX decisions that matter most

1. **Compare is one tap from anywhere**, and Home is a question, not a dashboard of charts.
2. **Four pillar tabs at most** (Home, Compare, Rewards, Insights). Cards and Settings live under "You".
3. **Value before sign-up** (anonymous comparison), and **no onboarding questionnaire**.
4. **Three rankings, never a single "savings" number.**
5. **Ask only decision-critical questions**, and remember the answers if the user agrees.
6. **"Why this card?" on every option**, with sources and verified dates. Calculations come from the engine. AI only ever phrases them, labelled.
7. **The user always confirms the card used.** The app never infers it from a recommendation or a receipt.
8. **Reward checks use six calm statuses** and never blame the bank.
9. **Insights are about card coverage, not spending.** The advisor can say "no change".
10. **Future features never appear before they exist.**

### 19.4 Decisions for you

| Decision | Options | My recommendation |
|---|---|---|
| "I bought this" in the MVP | A strict / **B bridge** / C full P2 | **B** (Section 16.3) |
| Anonymous comparison | On / off | **On** (value before sign-up). Rate-limited |
| UI name for Feature 4 | "Reward Leakage" / **"Reward check"** | **Reward check** |
| Advisor cadence | Weekly / **monthly** | **Monthly.** Weekly invites pressure and has little new data |
| When to add Hindi | MVP / P3 | **P3**, once the copy has stabilised |

### 19.5 Next steps

1. Low-fidelity wireframes for golden paths 1–3, then a clickable prototype of S06 → S08 → S09.
2. Usability test with 5 people per persona (P1, P2, P3), focusing on: understanding the three rankings, answering decision-critical questions, and trusting the "Why" panel.
3. Counsel review of S03 (consent), S31 (deletion) and all claims copy.
4. Lock the vocabulary in Section 4.3 as the content style guide before visual design.
