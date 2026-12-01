# Part 3: Screen-by-Screen Specifications

Covers section 10. Every screen uses the same template. **API** names refer to architecture [§12](../architecture/06-api.md). Money is always displayed from API decimal strings in Indian grouping (₹1,45,000), and the frontend never does money arithmetic.

**Screen index**

| Group | Screens |
|---|---|
| Public and onboarding | S01 Landing · S02 Sign in / Sign up · S03 Privacy & consent · S04 Your cards (first run) |
| Predict | S05 Home · S06 Smart Purchase · S07 Calculating · S08 Results · S09 Why this card? · S10 Points value · S11 Comparison history |
| Cards | S12 My Cards · S13 Add card · S14 Card details |
| Verify [P2] | S15 Record purchase · S16 Purchase saved · S17 Rewards hub · S18 Purchase detail · S19 Enter rewards · S20 Reward check · S21 Statement total · S22 Refund |
| Optimize [P3] | S23 Insights · Portfolio · S24 Spending profile · S25 Card Advisor inbox · S26 Suggestion detail |
| Receipt [P4] | S27 Upload receipt · S28 Reading receipt · S29 Check details |
| Account | S30 Settings & Privacy · S31 Delete account · S32 Public card page |
| Admin | A01 Admin sign-in · A02 Work queues · A03 Sources · A04 Document viewer · A05 Extraction review · A06 Rule editor · A07 Review & approve · A08 Publish · A09 Offers · A10 Reference scenarios · A11 Feedback & audit |

---

## Public and onboarding

### S01 Landing [MVP]
| Field | Specification |
|---|---|
| Purpose | Explain the promise. Get the visitor to a first comparison fast |
| What the user sees | Hero: "Know which card to use. Check you got your rewards." · **Compare a purchase** (primary) · Sign in (secondary) · 3-step explainer (Predict, Verify, Optimize) · "What we never ask for: card numbers, CVV, OTP, UPI PIN, bank passwords" · supported issuers as text · example result (static image of the three rankings) · footer: privacy, terms, grievance contact |
| Primary actions | Compare a purchase → S06 (anonymous) |
| Secondary actions | Sign in → S02 · How it works · Supported cards → catalogue |
| User inputs | None |
| Backend processing | None (static, cacheable) |
| Next screen | S06 or S02 |
| Alternative states | Signed-in visitor → redirect to S05 |
| Error states | n/a |
| Empty states | n/a |
| Success states | n/a |

### S02 Sign in / Sign up [MVP]
| Field | Specification |
|---|---|
| Purpose | Authenticate without passwords |
| What the user sees | "Continue with Google" · "Continue with email" (email field → 6-digit code) · reassurance line · links to the privacy notice and terms |
| Primary actions | Send code · Verify code · Continue with Google |
| Secondary actions | Resend code (after 30 s) · Use a different email |
| User inputs | Email · code |
| Backend processing | Identity provider flow. The backend only verifies the token afterwards |
| Next screen | New user → S03. Registered user → S05 or the return URL |
| Alternative states | Came from "Save this comparison" → after S03/S04, lands on the saved comparison |
| Error states | Wrong code · expired code · too many attempts · Google cancelled (Section 8.4) · IdP outage: "Sign-in is temporarily unavailable. Your saved data is safe." |
| Empty states | n/a |
| Success states | Redirect. No toast needed |

### S03 Privacy & consent [MVP]
| Field | Specification |
|---|---|
| Purpose | Capture informed, specific consent before any processing |
| What the user sees | A plain-language summary of what we collect and why (an itemised list) · link to the full notice (version + date) · **Required:** "Use my details to provide CardMetric" · **Optional, all off:** reward reminders [P2], product updates, AI-written summaries [P3], help improve merchant data (anonymous), receipt reading [P4]. Each toggle has one sentence of explanation · "I am 18 or older" checkbox |
| Primary actions | **Agree and continue** (enabled only when the required consent and 18+ are checked) |
| Secondary actions | Read full notice · Cancel (signs out) |
| User inputs | Toggles · 18+ confirmation |
| Backend processing | `POST /me/registration` → users row + consent ledger |
| Next screen | S04 |
| Alternative states | The notice version changed for an existing user → re-shown with "What changed" highlighted |
| Error states | Registration failed → "We couldn't finish setting up. Retry." (idempotent) |
| Empty states | n/a |
| Success states | Moves to S04 |

### S04 Your cards (first run) [MVP]
| Field | Specification |
|---|---|
| Purpose | Get the user's cards in with minimal effort |
| What the user sees | "Which credit cards do you have?" · search box · issuer chips · (if coming from an anonymous comparison) a prefilled list "Cards you compared" with ticks · "We never ask for card numbers" |
| Primary actions | Add cards (same flow as S13) · **Continue** |
| Secondary actions | Skip for now |
| User inputs | Card selections |
| Backend processing | `POST /me/cards` per card |
| Next screen | S05 (or the saved comparison) |
| Alternative states | Unsupported card → Request this card (see S13) |
| Error states | Add failed → per-card inline retry |
| Empty states | Nothing selected → Continue is labelled "Skip for now" |
| Success states | Chips appear in "Your cards (3)" |

---

## Predict

### S05 Home (intelligence dashboard) [MVP, grows in P2/P3]
| Field | Specification |
|---|---|
| Purpose | Start a decision quickly. Show what needs attention |
| What the user sees | **Quick compare bar** (merchant + amount + Compare) · **Recent comparisons** (last 3: merchant, amount, winner, effective cost) · **Rule changes affecting your cards** (if any) · [P2] **Rewards needing you** (count + top 2 items) · [P3] **Latest insight** (one line) · your cards as small chips (no art) |
| Primary actions | Compare (from the bar) |
| Secondary actions | Open a recent comparison · Open a pending reward item [P2] · Open an insight [P3] · "What changed" on a rule notice |
| User inputs | Merchant, amount (bar) |
| Backend processing | `GET /optimizations?limit=3`, `GET /verification/queue` [P2], `GET /portfolio/insights` (cached) [P3] |
| Next screen | S06 prefilled / S08 / S18 / S23 |
| Alternative states | No cards → the bar is replaced by "Add the cards you hold to start" [Add cards] · first run → "Compare your first purchase" with an example placeholder (not prefilled data) |
| Error states | Section fails to load → that card shows "Couldn't load. Retry". Other sections stay usable |
| Empty states | No comparisons → "Your comparisons will appear here" |
| Success states | n/a |

```text
┌──────────────────────────────────────────────┐
│  What are you about to buy?                  │
│  [ Merchant ▾        ] [ ₹ Amount  ] [Compare]│
├──────────────────────────────────────────────┤
│  Recent comparisons                          │
│  Amazon · ₹1,50,000 · Regalia Gold ₹1,43,816 │
│  Myntra · ₹3,200   · Regalia Gold ₹3,069     │
├──────────────────────────────────────────────┤
│  [P2] 2 reward checks need you         [View]│
├──────────────────────────────────────────────┤
│  ⓘ Regalia Gold rules changed on 15 May     │
│     5 points per ₹200 (was 4 per ₹150) [What changed]│
└──────────────────────────────────────────────┘
```

### S06 Smart Purchase (Compare form) [MVP]
| Field | Specification |
|---|---|
| Purpose | Capture the purchase precisely enough to calculate |
| What the user sees | Fields in order: **What are you buying?** (optional text) · **Paste a link** (optional) · **Shop** (required, type-ahead, "Other shop" → category) · **Category chip** (suggested, confirm) · **Price ₹** (required) · **When** (today; change within −365/+90 days) · **Payment** (Full payment / No-cost EMI with tenure, only if supported) · **Cards to compare** (chips, all held cards preselected, "Manage cards") · **I see a card offer at checkout** (adds an unverified offer) · **Compare** button |
| Primary actions | Compare |
| Secondary actions | Add offer · Manage cards · Clear |
| User inputs | Product name (≤ 200 characters), link, shop, category, price (₹1 – ₹1 crore), date, payment type, card selection, optional offer (bank, flat/percent, max, minimum, payment type, end date) |
| Backend processing | Merchant search `GET /merchants?q=`. Link → local domain parse only. Compare → `POST /optimizations` |
| Next screen | S07 → S08 |
| Alternative states | Anonymous → card picker shows the catalogue (max 5) · link recognised / not recognised / shortened (Feature 2 table) · EMI hidden when no selected card supports it |
| Error states | Missing shop or price → inline field errors · price out of range → "Enter an amount between ₹1 and ₹1,00,00,000" · free text containing a card number → "Please don't enter card numbers. We never need them." |
| Empty states | No cards → Compare disabled + "Add the cards you hold" / "Compare popular cards" |
| Success states | Moves to results |

```text
┌──────────────────────────────────────────────┐
│ What are you buying? (optional)              │
│ [ iPhone 18 Pro Max                       ]  │
│ Paste a link (optional)                      │
│ [ https://www.amazon.in/dp/…             ]  │
│   ✓ Recognised Amazon.in · enter the price   │
│ Shop  [ Amazon ▾ ]   Category [Smartphones ✓]│
│ Price [ ₹ 1,50,000 ]     When [ Today ▾ ]    │
│ Payment (•) Full  ( ) No-cost EMI [6 mo ▾]   │
│ Cards  [Regalia ✓] [SimplyCLICK ✓] [Amazon Pay ✓]│
│        Manage cards                          │
│ + I see a card offer at checkout             │
│                         [   Compare   ]      │
└──────────────────────────────────────────────┘
```

### S07 Calculating [MVP]
| Field | Specification |
|---|---|
| Purpose | Feedback during calculation |
| What the user sees | Results skeleton + "Checking 3 cards against verified rules and offers…" |
| Primary actions | None (Cancel returns to S06 with inputs kept) |
| Secondary actions | n/a |
| User inputs | n/a |
| Backend processing | `POST /optimizations` (typically < 1 s) |
| Next screen | S08 |
| Alternative states | Over 3 s → "Still working…". Over 10 s → "This is taking longer than usual" + Retry |
| Error states | 5xx → "We couldn't calculate this right now. Your inputs are saved." [Retry] · 429 → anonymous: "Sign in to keep comparing" |
| Empty states | n/a |
| Success states | Results appear |

### S08 Results [MVP]
| Field | Specification |
|---|---|
| Purpose | The decision |
| What the user sees | **Purchase summary** (Amazon · ₹1,50,000 · Full payment · [Edit]) · **Decision-critical banner** (0–3 questions, Yes / No / Not sure) · **Tabs:** Lowest estimated effective cost (default) · Best immediate price · Highest reward value · **Option cards** (rank, card nickname, confidence, Pay now, Cashback, Points ≈ ₹, Fees, Effective cost, range bar if uncertain, offers applied, up to 2 assumptions, "Why this card?", [P2] "I bought this") · **Not ranked** (unsupported/ineligible with reasons) · **Offers today** (verified offers found / none + "Add an offer you see") · disclaimer |
| Primary actions | Answer a question · Open Why · [P2] I bought this |
| Secondary actions | Switch tab · Open Points value · Edit purchase · Change how I redeem · New comparison |
| User inputs | Answers to questions · edits |
| Backend processing | `POST /optimizations/{id}/answers` (re-run, linked) · `GET …/trace` (lazy) |
| Next screen | S09 / S10 / S15 |
| Alternative states | Practically-equal badge · Low confidence range · all cards ineligible ("None of your cards earn rewards on this") · offer expired note · rule-change notice for a card |
| Error states | Trace load fails (only the panel errors) · answer re-run fails → "Couldn't update. Retry" (the old results stay) |
| Empty states | n/a (S06 prevents a comparison with no cards) |
| Success states | "Results updated with your answer" toast. "Remember this for next time" offers to save the fact in Settings |

```text
┌──────────────────────────────────────────────────────┐
│ Amazon · ₹1,50,000 · Full payment            [Edit]  │
├──────────────────────────────────────────────────────┤
│ ❓ Two details could change the best card:            │
│   Are you an Amazon Prime member?   [Yes][No][Not sure]│
│   Used HDFC's ₹5,000 iPhone offer on Regalia?  [Yes][No]│
├──────────────────────────────────────────────────────┤
│ [Lowest effective cost] [Best immediate price] [Highest reward value]│
├──────────────────────────────────────────────────────┤
│ 1 Regalia Gold                    Confidence: Medium │
│   Pay now ₹1,45,000  (₹5,000 HDFC instant discount)  │
│   Points 3,625 ≈ ₹1,184 · how?    Cashback –  Fees – │
│   Lowest estimated effective cost   ₹1,43,816        │
│   Assumes you haven't used this offer yet.  [Change] │
│   Why this card? ›                  [I bought this]  │
├──────────────────────────────────────────────────────┤
│ 2 Amazon Pay ICICI   Effective ₹1,45,500 (₹1,42,500 if Prime)│
│ 3 SimplyCLICK        Effective ₹1,48,125             │
├──────────────────────────────────────────────────────┤
│ Offers today: 1 verified HDFC offer · + Add one you see│
│ Estimates from published card terms. Your bank decides final rewards.│
└──────────────────────────────────────────────────────┘
```

### S09 Why this card? (panel) [MVP]
| Field | Specification |
|---|---|
| Purpose | Make the recommendation understandable and checkable |
| What the user sees | Sections 1–10 from Feature 5: summary · money · rewards considered · offers · caps & exclusions · assumptions · what could change this · sources (verified date, rule version) · show full calculation · footer |
| Primary actions | Close |
| Secondary actions | Open a source (official link, new tab) · Change an assumption (re-run) · Show full calculation · Points value |
| User inputs | Assumption changes |
| Backend processing | `GET /optimizations/{id}/options/{option_id}/trace` |
| Next screen | Back to S08 |
| Alternative states | Stale rules banner · unmodelled terms listed · [P3] AI summary block with label and toggle |
| Error states | Trace failed → "Couldn't load the details. [Retry]" |
| Empty states | n/a |
| Success states | n/a |

```text
┌ Why Regalia Gold? ─────────────────────────── ✕ ┐
│ Lowest estimated effective cost: ₹1,43,816       │
│ Price ₹1,50,000 − discount ₹5,000 = pay ₹1,45,000│
│ 3,625 points (5 per ₹200) ≈ ₹1,184 as vouchers   │
├ Rewards considered ──────────────────────────────┤
│ ✓ Base: 5 points per ₹200            source ↗   │
│ ✗ 5X partner bonus: Amazon isn't a partner      │
├ Caps & exclusions checked ───────────────────────┤
│ ✓ Not fuel / wallet / rent / government          │
│ ✓ No cap reached                                 │
├ Assumptions ─────────────────────────────────────┤
│ • You haven't used HDFC's ₹5,000 offer  [Change] │
├ What could change this ──────────────────────────┤
│ • If you're a Prime member, Amazon Pay ICICI     │
│   becomes best (₹1,42,500)                       │
├ Sources ─────────────────────────────────────────┤
│ HDFC Bank Regalia Gold terms · verified 20 Nov 2026│
│ Rules version 5 (from 15 May 2026)               │
│ Terms we don't model (2) ›                       │
│ Show full calculation ›                          │
└──────────────────────────────────────────────────┘
```

### S10 Points value (sheet) [MVP]
| Field | Specification |
|---|---|
| Purpose | Show how points are valued and let the user change the method |
| What the user sees | "3,625 points on Regalia Gold" · rows by redemption method (value, ₹/point, conditions, availability, "Used in your results") · notes on conflicting or "up to" values · footer on terms and verification date |
| Primary actions | Change how I redeem |
| Secondary actions | Open the source · Close |
| User inputs | Profile choice (Cash-like / Vouchers & products / Travel bookings / Pick one method) |
| Backend processing | `PUT /me/valuation-preferences` → re-run the current comparison |
| Next screen | S08 (updated) |
| Alternative states | Merchant balance card (single row, "usable on Amazon only") · below the minimum redemption · suspended method greyed |
| Error states | Save failed → keep the old method, toast "Couldn't save. Retry" |
| Empty states | No method available → "Points valued at ₹0 (no redemption method available)" |
| Success states | "Points now valued for travel bookings" toast |

### S11 Comparison history [MVP]
| Field | Specification |
|---|---|
| Purpose | Revisit past decisions |
| What the user sees | List: date · merchant · amount · winner · effective cost · [P2] "Purchased" tag |
| Primary actions | Open → S08 (stored result, as calculated then, with "Calculated on {date}") |
| Secondary actions | Compare again with today's rules (new comparison) · Delete |
| User inputs | n/a |
| Backend processing | `GET /optimizations` (cursor pagination) |
| Next screen | S08 |
| Alternative states | Results older than 12 months show the summary only (full detail pruned) |
| Error states | Load failure → retry |
| Empty states | "No comparisons yet. [Compare a purchase]" |
| Success states | n/a |

---

## Cards

### S12 My Cards [MVP]
| Field | Specification |
|---|---|
| Purpose | Manage the cards the engine uses (inputs, not a wallet) |
| What the user sees | Text rows: nickname · card name · network · "Rules verified {date}" · confidence · warnings (stale, retired) |
| Primary actions | Add a card |
| Secondary actions | Open card details · Remove |
| User inputs | n/a |
| Backend processing | `GET /me/cards` |
| Next screen | S13 / S14 |
| Alternative states | Stale or retired badges |
| Error states | Load failure → retry |
| Empty states | "Add the credit cards you already hold. We only need the card's name, never its number." [Add a card] |
| Success states | Toast after add or remove |

### S13 Add card (search → variant → preview) [MVP]
| Field | Specification |
|---|---|
| Purpose | Identify the exact card variant |
| What the user sees | Step 1: search + issuer chips + results grouped by family · Step 2: variant list (network, any variant name) + helper "Check the network logo on your card" · Step 3: preview (earning summary, partners, exclusions, fees, points value range, verified date, terms we don't model) |
| Primary actions | Add to my cards |
| Secondary actions | Back · Request this card · View full card details |
| User inputs | Search text · variant choice · nickname |
| Backend processing | `GET /catalog/cards?q=`, `GET /catalog/cards/{slug}`, `POST /me/cards` |
| Next screen | S12 (or the origin: S06 / S04) |
| Alternative states | Unsupported (Add disabled, Request) · stale · closed to new applicants · retired (warning) · already added |
| Error states | Search failed → retry · add failed → retry · duplicate nickname → "Choose a different nickname" |
| Empty states | No search results → suggestions + Request this card |
| Success states | "Regalia Gold added · rules loaded (verified 20 Nov 2026)" + Add another / Done |

### S14 Card details [MVP]
| Field | Specification |
|---|---|
| Purpose | Show what CardMetric knows about this card and how fresh it is. Holder settings |
| What the user sees | Header (name, network, issuer, verified date, confidence) · Earning · Partner bonuses · Caps · Not eligible for rewards · Fees & waiver · Redeeming points (link to S10 with the user's method) · Terms we don't model · Version history · Sources · [Holder] nickname, statement day, anniversary month, Change variant, Remove |
| Primary actions | Edit holder settings |
| Secondary actions | Version history · Report an issue · Open source |
| User inputs | Nickname, statement day (1–31), anniversary month, variant change |
| Backend processing | `GET /catalog/cards/{slug}`, `PATCH /me/cards/{id}`, feedback endpoint |
| Next screen | n/a |
| Alternative states | Variant change with recorded purchases → "Apply to past purchases?" dialog [P2] |
| Error states | Save failed → retry |
| Empty states | n/a |
| Success states | "Saved" toast. Variant change → "Expected rewards for 3 purchases updated" [P2] |

---

## Verify [P2]

### S15 Record purchase [P2] (MVP bridge from "I bought this")
| Field | Specification |
|---|---|
| Purpose | Record a completed purchase |
| What the user sees | **Card you paid with** (required. Prefilled only when coming from a result, and highlighted for confirmation) · shop · amount charged to card · purchase date · payment type · offer received? (only if the comparison applied one) · note (optional) · [P4] Upload receipt |
| Primary actions | Save purchase |
| Secondary actions | Upload receipt [P4] · Cancel |
| User inputs | Card, shop, amount (> 0), date (not in the future), payment type, offer received (yes / no / amount), note (≤ 500 characters, card-number check) |
| Backend processing | `POST /transactions` with `Idempotency-Key` |
| Next screen | S16 |
| Alternative states | Different card than recommended (note on S16) · possible duplicate prompt |
| Error states | Field validation · network failure → "Not saved yet. Retry" (safe to retry) |
| Empty states | No cards → "Add the card you used first" [Add card] |
| Success states | S16 |

```text
┌ Record purchase ────────────────────────────────┐
│ Which card did you actually pay with? *          │
│ (•) Regalia (recommended)  ( ) SimplyCLICK  ( ) Amazon Pay│
│ Shop [ Amazon ]     Amount charged [ ₹1,45,000 ] │
│ Date [ 2 Dec 2026 ] Payment (•) Full ( ) EMI     │
│ Did you get HDFC's ₹5,000 instant discount?      │
│ (•) Yes  ( ) No  ( ) Different amount [ ₹ ]      │
│ Note (optional) [                          ]     │
│                          [ Save purchase ]       │
└──────────────────────────────────────────────────┘
```

### S16 Purchase saved [P2]
| Field | Specification |
|---|---|
| Purpose | Confirm and set expectations |
| What the user sees | "Saved" · expected rewards (e.g. 3,625 points) · expected by ~date · rules used (version + date) · notes (different card used, rules changed since the comparison) · **Remind me when rewards should arrive** toggle |
| Primary actions | View purchase |
| Secondary actions | Done · Turn on reminders (asks for consent if needed) |
| User inputs | Reminder toggle |
| Backend processing | Consent update if toggled |
| Next screen | S18 / origin |
| Alternative states | No rules for that date → "Expected rewards can't be calculated (no verified rules for this date)" |
| Error states | n/a |
| Empty states | n/a |
| Success states | The screen itself |

### S17 Rewards hub (Purchases · Reward checks) [P2]
| Field | Specification |
|---|---|
| Purpose | The VERIFY home: what's pending, what's checked |
| What the user sees | Tabs: **Needs you** (questions, rewards due) · **All purchases** · **Checked** · summary per card for the period (expected vs received, in the card's unit; an unexplained difference ≈ ₹ as an estimate) · + Record purchase · Enter statement total |
| Primary actions | Open an item |
| Secondary actions | Record purchase · Statement total · Filters (card, status, date) |
| User inputs | Filters |
| Backend processing | `GET /verification/queue`, `GET /transactions` |
| Next screen | S18 / S15 / S21 |
| Alternative states | All matched → "All checked purchases matched" |
| Error states | Load failure → retry |
| Empty states | "Record a purchase after you buy, and we'll check your rewards when they arrive." [Record purchase] |
| Success states | n/a |

### S18 Purchase detail [P2]
| Field | Specification |
|---|---|
| Purpose | The single place for one purchase's story |
| What the user sees | Header (shop, amount, card, date) · **timeline** (Compared → Purchased → Expected by → Received → Checked) · expected rewards with components and posting window · rules used + "How we calculated expected rewards" (S09 variant) · actual entries · latest reward check status + link · notices (rule correction, cap reallocation) |
| Primary actions | Enter rewards received |
| Secondary actions | Record refund · Edit · Delete · Open comparison |
| User inputs | n/a |
| Backend processing | `GET /transactions/{id}`, `GET …/predictions`, `GET …/reconciliation` |
| Next screen | S19 / S20 / S22 |
| Alternative states | Refunded (greyed, invalidated) · overdue (amber "Rewards due") |
| Error states | Load failure → retry |
| Empty states | No actual rewards → "Not entered yet" |
| Success states | Toasts after edits |

### S19 Enter rewards (sheet) [P2]
| Field | Specification |
|---|---|
| Purpose | Capture what was actually credited |
| What the user sees | Unit label from the card (points / ₹ cashback / Amazon Pay balance) · quantity · date credited · optional split (base / bonus) · "Has this purchase been refunded or reversed?" (No / Yes → S22) · helper: "Find this in your card statement or bank app" |
| Primary actions | Save and check |
| Secondary actions | I only know my statement total → S21 |
| User inputs | Quantity (0 – 10,00,000; negative only for reversals, via "Points were reversed"), date (≥ purchase date, ≤ today + 7), split |
| Backend processing | `POST /transactions/{id}/actual-rewards` (`Idempotency-Key`) → reconciliation |
| Next screen | S20 |
| Alternative states | Second entry (a later bonus credit) → added to the earlier ones |
| Error states | Validation · duplicate entry ("You entered 250 on 16 Jan already. Add again?") |
| Empty states | n/a |
| Success states | S20 |

### S20 Reward check (report) [P2]
| Field | Specification |
|---|---|
| Purpose | The verdict and what to do next |
| What the user sees | Status label + headline ("You received 250 points; we expected 400.") · difference · most likely cause · **pending question** (if any) · "What we checked" list · rules used (version, verified date) · **bank query template** (for Difference requiring investigation) · history of earlier checks |
| Primary actions | Answer the question / Copy bank query |
| Secondary actions | Edit or remove the entry · Mark as resolved (after following up) · Why (calculation) |
| User inputs | Answers |
| Backend processing | `POST /reconciliations/{id}/answers` → re-run |
| Next screen | Stays (updated) / S18 |
| Alternative states | Matched · Difference explained (confirmed / probable) · Need more information · Investigation · Refunded · Awaiting (bonus pending) · more than expected |
| Error states | Re-run failed → the previous verdict stays + retry |
| Empty states | n/a |
| Success states | Status changes with a short animation and "Updated with your answer" |

```text
┌ Reward check · Myntra · ₹3,200 · Regalia Gold ──┐
│ Need one more detail                              │
│ You received 250 points; we expected 400.         │
│ Most likely: the 5X bonus is capped at 5,000      │
│ points a month.                                   │
│ Did you spend about ₹48,400 or more at Myntra,    │
│ Nykaa, Reliance Digital or M&S with this card     │
│ earlier in December?   [Yes] [No] [Not sure]      │
│ What we checked: ✓ cap ✓ exclusions ✓ rounding    │
│ ✓ rule changes ✓ refunds                          │
│ Rules used: v5 (from 15 May 2026), verified 20 Nov│
└───────────────────────────────────────────────────┘
```

### S21 Statement total [P2]
| Field | Specification |
|---|---|
| Purpose | Verify when the bank shows only statement-level points |
| What the user sees | Card · statement end date · points (or cashback) credited on that statement · "Did you record every purchase on this card in this period?" (Yes / No) · list of the recorded purchases in that cycle |
| Primary actions | Check statement |
| Secondary actions | Add a missing purchase |
| User inputs | Card, date, total, completeness answer |
| Backend processing | `POST /statement-rewards` → group reconciliation |
| Next screen | Group report (S20 variant) |
| Alternative states | Statement day unknown → ask once and save it to the card |
| Error states | Validation |
| Empty states | No recorded purchases in that cycle → "Nothing recorded for this period. Record purchases first." |
| Success states | Group verdict. Each purchase shows "Checked with your Jan statement" |

### S22 Refund (sheet) [P2]
| Field | Specification |
|---|---|
| Purpose | Record a refund or reversal |
| What the user sees | Full / Partial · amount (for partial) · date · type (refund, reversal, chargeback) |
| Primary actions | Save |
| Secondary actions | Cancel |
| User inputs | Type, amount (≤ remaining charged amount), date |
| Backend processing | `POST /transactions/{id}/adjustments` → new expected rewards → re-check |
| Next screen | S18 (updated) |
| Alternative states | Full → status "Refunded: no rewards expected (points may be reversed)" |
| Error states | Amount above the charged amount → inline error |
| Empty states | n/a |
| Success states | "Refund recorded. Expected rewards updated to 260 points." |

---

## Optimize [P3]

### S23 Insights · Portfolio [P3]
| Field | Specification |
|---|---|
| Purpose | How well your cards cover how you spend |
| What the user sees | **Data basis banner** + sufficiency label · date filter · **Category coverage** (spend/month, best card you hold, return %, best available, yearly gap) · **Missed benefits on cards you already hold** · **Card usage** (share of recorded purchases) · **Overlaps** · link to Card Advisor |
| Primary actions | Open a category / a missed-benefit item |
| Secondary actions | Edit spending profile (S24) · Change dates |
| User inputs | Date filter |
| Backend processing | `GET /portfolio/insights?months=` |
| Next screen | S08 (comparison for a past purchase, rules at that date) / S24 / S25 |
| Alternative states | Low sufficiency ("Early estimate") · weak coverage tags · "Well covered" |
| Error states | Load failure → retry |
| Empty states | "Not enough information yet" + [Add spending profile] [Record purchases] |
| Success states | n/a |

### S24 Spending profile (sheet) [P3]
| Field | Specification |
|---|---|
| Purpose | Rough monthly spend per category, to complement recorded purchases |
| What the user sees | Categories with ₹ inputs or ranges (Online shopping, Dining, Travel, Groceries, Fuel, Utilities, Entertainment, Other) · "Used only to estimate how your cards cover your spending" |
| Primary actions | Save |
| Secondary actions | Clear profile |
| User inputs | Amounts (optional, ₹0 – ₹10,00,000) |
| Backend processing | `PUT /me/spend-profile` → snapshot refresh |
| Next screen | S23 |
| Alternative states | n/a |
| Error states | Validation |
| Empty states | All blank allowed |
| Success states | "Insights updated" |

### S25 Card Advisor inbox [P3]
| Field | Specification |
|---|---|
| Purpose | Rare, honest new-card verdicts |
| What the user sees | Latest verdict card ("You're well covered" or "A travel card could add about ₹6,200 a year") · saved items · past verdicts · "How the advisor works" link |
| Primary actions | Open a verdict |
| Secondary actions | Saved filter |
| User inputs | n/a |
| Backend processing | `GET /advisor/recommendations` |
| Next screen | S26 |
| Alternative states | Not enough data |
| Error states | Load failure → retry |
| Empty states | First month: "We'll review your card fit after you've recorded a few purchases or added a spending profile." |
| Success states | n/a |

### S26 Suggestion detail [P3]
| Field | Specification |
|---|---|
| Purpose | Decide with full costs visible |
| What the user sees | Verdict + **net annual benefit breakdown** (new rewards − rewards lost on current cards − annual fee if not waived − joining fee) · confidence + data basis · **Existing vs suggested** by category · fees and waiver condition · issuer's published eligibility criteria ("We don't check your eligibility") · terms we don't model · official links |
| Primary actions | Save · Dismiss (with reason) |
| Secondary actions | Card details · Open the bank's website (interstitial) · Mark as applied |
| User inputs | Dismiss reason |
| Backend processing | `POST /advisor/recommendations/{id}/feedback` |
| Next screen | S25 |
| Alternative states | Apply link missing → T&C only |
| Error states | Feedback failed → retry |
| Empty states | n/a |
| Success states | "Saved" / "Dismissed. We won't suggest this card again for 90 days." |

```text
┌ A travel card could add about ₹6,200 a year ────┐
│ Confidence: Medium · based on 6 months + profile  │
│ New rewards on travel & dining      + ₹9,950      │
│ Rewards you'd stop earning elsewhere − ₹1,250     │
│ Annual fee (not waived at your spend) − ₹2,500    │
│ Net estimated benefit                 ₹6,200/yr   │
│ Existing vs suggested ›   Eligibility (issuer) ›  │
│ [Save] [Dismiss]   Opens the bank's website ↗     │
└───────────────────────────────────────────────────┘
```
*(Numbers in this wireframe are placeholders. Real values come from the advisor simulation.)*

---

## Receipt [P4]

### S27 Upload receipt [P4]
| Field | Specification |
|---|---|
| Purpose | Start receipt reading |
| What the user sees | Take photo · Choose file · accepted types and size · privacy line ("Image deleted after reading unless you keep it") · Keep a copy toggle (off) |
| Primary actions | Take photo / Choose file |
| Secondary actions | Enter manually |
| User inputs | File · keep-copy toggle |
| Backend processing | Client checks → upload |
| Next screen | S28 |
| Alternative states | Consent off → consent sheet first |
| Error states | Type / size errors (Feature 10 table) |
| Empty states | n/a |
| Success states | Moves to S28 |

### S28 Reading receipt [P4]
| Field | Specification |
|---|---|
| Purpose | Processing feedback |
| What the user sees | Thumbnail + progress steps (Uploading → Checking file → Reading) + "Usually under 20 seconds" |
| Primary actions | Cancel |
| Secondary actions | n/a |
| User inputs | n/a |
| Backend processing | Validation, malware scan, re-encode, extraction |
| Next screen | S29 |
| Alternative states | Over 20 s → "Taking longer than usual" |
| Error states | Not a receipt · unreadable · timeout → Enter manually (prefilled) / Retake |
| Empty states | n/a |
| Success states | S29 |

### S29 Check details [P4]
| Field | Specification |
|---|---|
| Purpose | Confirm the extracted fields. **The card is chosen by the user** |
| What the user sees | Receipt image (zoomable) · fields: shop, date, total, items (editable, low-confidence fields highlighted) · **Card you paid with** (empty, required) · payment type |
| Primary actions | Save purchase |
| Secondary actions | Retake · Discard |
| User inputs | Corrections, card, payment type |
| Backend processing | `POST /transactions` (source = receipt). Image deleted unless kept |
| Next screen | S16 |
| Alternative states | Several totals → choose · possible duplicate prompt |
| Error states | Validation · save failure → retry |
| Empty states | Nothing extracted → all fields empty, with "We couldn't read the details. Please enter them." |
| Success states | S16 |

```text
┌ Check details ───────────────────────────────────┐
│ [receipt image]   Shop  [ Croma            ] ✓    │
│                   Date  [ 12 Dec 2026      ] ⚠ check│
│                   Total [ ₹ 54,990         ] ✓    │
│                   Items: OnePlus 15 (1)           │
│ Which card did you pay with? *  (a receipt can't tell us)│
│ ( ) Regalia  ( ) SimplyCLICK  ( ) Amazon Pay      │
│                           [ Save purchase ]       │
└───────────────────────────────────────────────────┘
```

---

## Account and public

### S30 Settings & Privacy [MVP]
| Field | Specification |
|---|---|
| Purpose | Control data, permissions and preferences |
| What the user sees | Profile (name, email) · **Privacy & consents** (toggle per purpose, notice version) · **How I redeem points** (per program) · **Details that affect rewards** (Prime membership, etc.) · Notifications (reminders, rule changes, monthly digest, all opt-in) · Download my data · Delete account · Help & grievance (contact, form) |
| Primary actions | Toggle consents · Save preferences |
| Secondary actions | Download data · Delete account · Contact |
| User inputs | Toggles, selections, facts |
| Backend processing | `PUT /me/consents`, `PUT /me/valuation-preferences`, `PUT /me/facts`, `POST /me/exports` |
| Next screen | n/a |
| Alternative states | Withdrawing a consent shows what stops ("Reminders will stop") |
| Error states | Save failed → revert the toggle + retry |
| Empty states | n/a |
| Success states | Toasts. Export → "We'll email a secure download link" or an in-app download when ready |

### S31 Delete account [MVP]
| Field | Specification |
|---|---|
| Purpose | Real, understandable deletion |
| What the user sees | What will be deleted · what is retained by law, for how long and why (wording per counsel) · 7-day undo window · type "DELETE" to confirm |
| Primary actions | Delete my account |
| Secondary actions | Download my data first · Cancel |
| User inputs | Confirmation text |
| Backend processing | `POST /me/deletion-requests` → deletion job |
| Next screen | Signed out → landing with "Your account is scheduled for deletion on {date}" |
| Alternative states | Undo within 7 days by signing in → "Cancel deletion" |
| Error states | Request failed → retry |
| Empty states | n/a |
| Success states | Confirmation email (if an email exists) |

### S32 Public card page & catalogue [MVP]
| Field | Specification |
|---|---|
| Purpose | A transparent, shareable view of what we know about a card (no account needed) |
| What the user sees | The same content as S14 without holder settings · "Compare with this card" CTA · catalogue: list by issuer with support status |
| Primary actions | Compare with this card |
| Secondary actions | Sources · version history · Sign in to add to my cards |
| User inputs | n/a |
| Backend processing | `GET /catalog/cards/{slug}` (server-rendered, cacheable) |
| Next screen | S06 (anonymous) / S02 |
| Alternative states | Unsupported card page → "Rules not yet verified" |
| Error states | 404 → "We don't have this card" + catalogue |
| Empty states | n/a |
| Success states | n/a |

---

## Admin

| Screen | Purpose | What the admin sees | Primary actions | Backend | States |
|---|---|---|---|---|---|
| **A01 Admin sign-in** | Strong authentication | Separate sign-in, MFA (security key / TOTP) | Sign in | Admin IdP tenant | MFA missing → blocked. Role missing → "No admin access" |
| **A02 Work queues** | What needs doing | Queues: source changes detected · extraction jobs ready · drafts awaiting my review · versions to publish · offers expiring in 3 days · stale cards (>90 days) · user feedback · reconciliation signals (e.g. many `ALT_CAP_INTERPRETATION` matches) | Open item | `/admin/*` lists | Empty queue → "All clear" |
| **A03 Sources** | Registry of official URLs and documents | Table: URL, issuer, fetch policy (auto/manual), terms reviewed, last checked/changed, status | Add source · Upload document | `/admin/source-watches`, `/admin/source-documents` | Blocked / paused sources flagged. Upload errors (type, size, malware) |
| **A04 Document viewer** | Read and cite the source | PDF/HTML viewer with page numbers · text diff vs the previous document · create citation (select text → quote verified ✓/✗) | Create citation · Start AI extraction [arch. P2] | `/citations`, `/extractions` | Scanned PDF → "No text layer: needs OCR / manual". Quote not found → red |
| **A05 Extraction review** | Accept, edit or reject AI drafts | Candidates list (GREEN/AMBER/RED) · each shows the quote highlighted in the document, the proposed rule, checks (quote found, numbers match, ranges, diff) · ambiguities list | Accept · Edit · Reject (reason) | `/admin/extraction-candidates/{id}` | RED can't be accepted unedited. Job failed → "Enter manually" |
| **A06 Rule editor** | Build a draft version | Tabs: Earning rules · Conditions · Caps · Sets (partners, MCC) · Exclusions · Fees · Redemption · Eligibility text · Terms we don't model · every row needs a citation | Save draft · Submit for review | `PUT /admin/rule-versions/{id}/content` | Validation errors per field path. Missing citations listed |
| **A07 Review & approve** | Maker-checker | Field diff vs the current version by `rule_key` · citations side by side · **impact report** (reference scenario changes, affected users, open predictions) · approve disabled for the author | Approve · Reject (reason) | `/approve`, `/reject`, `/impact` | Author viewing → "You created this draft; another reviewer must approve" |
| **A08 Publish** | Make it live with dates | Valid from / to · close previous version? · step-up re-auth · confirmation of impact | Publish | `/publish` | Overlap → 409 explained. Failing reference scenarios → blocked with list |
| **A09 Offers** | Curate offers | Offer editor (merchant, issuer/cards, benefit, min, cap, validity, payment types, usage limits, rewards policy, citation) · compatibility matrix · expiring soon | Save · Submit · Publish · Withdraw | `/admin/offers` | Expired → auto-hidden. Missing citation → blocked |
| **A10 Reference scenarios** | Hand-verified tests per card version | Scenario list, inputs, expected outputs, author/verifier, last run result | Add scenario · Run against draft | `/admin/golden-*` | Mismatch → diff shown, requires acknowledgement |
| **A11 Feedback & audit** | Close the loop with users. Traceability | Feedback queue (card requests, info issues, advisor "data seems wrong") · audit log filtered by entity | Resolve feedback · Filter audit | `/admin/feedback`, `/admin/audit-logs` | n/a |
