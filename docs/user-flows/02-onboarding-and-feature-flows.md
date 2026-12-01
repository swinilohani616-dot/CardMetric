# Part 2: Onboarding and Detailed Feature Flows

Covers sections 8–9. Diagram references (D2–D11) point to [04-journeys-and-diagrams.md](04-journeys-and-diagrams.md). Screen IDs (S01…, A01…) point to [03-screen-specifications.md](03-screen-specifications.md). API paths come from architecture [§12](../architecture/06-api.md).

---

## 8. First-Time User Onboarding [MVP]

### 8.1 Principles

1. **Value before sign-up.** A visitor can run a real comparison without an account.
2. **At most three steps to the first useful result** for a signed-up user: sign in → add cards → compare.
3. **No profiling questionnaire.** Facts that change results (Prime membership, statement date, offer usage) are asked **only when they would change a result**.
4. **Consent is specific and unticked by default.** Only the core service is required. Every optional purpose is off until the user turns it on.
5. **Say what we never ask for:** "We never ask for card numbers, CVV, OTP, UPI PIN or bank passwords." This appears on the landing page, the sign-up screen and the Add card flow.

### 8.2 Path 1: Try first, then sign up (recommended default)

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| 1 | Opens cardmetric (from search/share) | **S01 Landing** | Static page. Hero: "Know which card to use. Check you got your rewards." CTA **"Compare a purchase"**, plus secondary "Sign in" | Step 2 |
| 2 | Taps "Compare a purchase" | **S06 Smart Purchase** (anonymous mode) | No account. Card picker shows the **catalogue** instead of "my cards" (up to 5) | Step 3 |
| 3 | Enters Amazon, ₹1,50,000, picks 3 catalogue cards, taps Compare | S07 loading → **S08 Results** | `POST /optimizations` (anonymous, rate-limited, kept 24 h). Full results, same as for signed-in users | Step 4 |
| 4 | Sees results. Banner: "Save this comparison and your cards" | S08 | n/a | Step 5 (or leave) |
| 5 | Taps "Save" | **S02 Sign in / Sign up** | IdP sign-up: email code or Google | Step 6 |
| 6 | Completes sign-up | **S03 Privacy & consent** | Shows the versioned privacy notice with toggles per purpose. Requires an 18+ confirmation | Step 7 |
| 7 | Accepts | S03 → **S04 Your cards** (prefilled with the 3 cards from step 3) | `POST /me/registration`. The anonymous comparison is attached to the new account | Step 8 |
| 8 | Confirms "These are cards I hold" (can untick any) | S04 | `POST /me/cards` for each | **S05 Home**, with the saved comparison at the top |

### 8.3 Path 2: Sign up first

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| 1 | Taps "Sign in" on landing | S02 | IdP flow | 2 |
| 2 | New account | S03 Privacy & consent | Registration | 3 |
| 3 | Adds cards (search, variant, add) or taps "Skip for now" | **S04 Your cards** (first-run version of the Add card flow) | `POST /me/cards` | 4 |
| 4 | Lands on Home | **S05 Home** (first-run state) | Shows "Compare your first purchase" with the quick compare bar focused | First comparison (Feature 2) |

### 8.4 Returning sign-in

| Situation | Screen / response | Next |
|---|---|---|
| Valid session | Straight to **S05 Home** (or the deep-linked page) | n/a |
| Session expired | Silent refresh. If that fails → S02 with "Please sign in again" and a return URL | Back to the original page |
| Email code wrong | Inline: "That code didn't work. Check the latest email or resend." (IdP throttles retries) | Retry / Resend |
| Code expired | "This code has expired." [Send a new code] | Retry |
| Too many attempts | "Too many attempts. Try again in a few minutes." | Wait |
| Google sign-in cancelled | Returns to S02 with no error banner | n/a |
| Signed in but not registered (consent never given) | Forced to **S03** before any app page | n/a |

### 8.5 What onboarding deliberately does not ask

| Not asked during onboarding | Asked instead… |
|---|---|
| Income, age details beyond "18+", phone number | Never |
| Card numbers, last 4 digits | Never |
| Amazon Prime membership | On results, only if it changes the winner |
| Statement date per card | When a cycle-based cap affects a result or a reward check |
| Spending profile | In Insights [P3], optional |
| Notification preferences | When the first purchase is recorded [P2]: "Remind me when rewards should arrive?" |

See **D2: First-time user onboarding**.

---

## 9. Detailed User Flows for All 10 Features

### Feature 1: Personalized Card Selection [MVP]

**Purpose:** tell the engine which exact card variants the user holds. **Pillar:** input to all three.
**Entry points:** onboarding S04 · You → My Cards (**S12**) · the Compare form's "Manage cards" or empty state · "Add these cards" after an anonymous comparison.

| # | User action | Screen | System response (module / API) | Next |
|---|---|---|---|---|
| 1 | Opens My Cards | **S12 My Cards** | `GET /me/cards`. Rows show nickname, card name, network, "Rules verified 20 Nov 2026", confidence | 2 |
| 2 | Taps **Add a card** | **S13 Add card**: search step | Search box with focus. Issuer chips (HDFC Bank, SBI Card, ICICI Bank, Axis Bank, …) | 3 |
| 3 | Types "regalia" or taps the HDFC chip | S13: results | `GET /catalog/cards?q=` (type-ahead, 250 ms debounce). Results grouped by card family | 4 |
| 4 | Taps "Regalia Gold" | S13: **variant step** | Shows the variants by network (Visa / Mastercard / RuPay), with a helper: "Check the network logo on your card" | 5 |
| 5 | Picks "Regalia Gold · Visa" | S13: **preview sheet** | `GET /catalog/cards/{slug}`. Shows: base earn "5 points per ₹200", 5X partners, key exclusions, annual fee + waiver, points value range, "Verified on 20 Nov 2026 · Source: HDFC Bank", "2 terms we don't model" | 6 |
| 6 | Taps **Add to my cards** (nickname prefilled "Regalia") | S13 | `POST /me/cards` | 7 |
| 7 | n/a | S12 with toast "Regalia Gold added · rules loaded (verified 20 Nov 2026)" + **Add another** / **Done** | Card available to Compare immediately | Done → back to origin (Compare form if it came from there) |

**Alternative paths and states**

| Case | What the user sees | Next action |
|---|---|---|
| Search finds nothing | "No match for 'xyz'. Check the spelling, or browse by bank." | Issuer chips / **Request this card** (stores only the typed name → admin feedback queue) |
| Card is in the catalogue but **not supported** (no published rules) | The preview shows "We don't have verified rules for this card yet", and the Add button is disabled | **Request this card** ("We'll notify you when it's supported", only if reminders consent is on) |
| Card has rules but they are **stale** (>90 days) | Preview badge: "Rules last verified 97 days ago. Results may be less certain" | Add anyway |
| Card **closed to new applicants** | Badge "No longer issued, rules still supported" | Add |
| Card **retired** (rules no longer maintained) | "We no longer maintain rules for this card. Results will be marked uncertain." | Add anyway (LOW confidence) or cancel |
| Already added | "Already in your cards as 'Regalia'." | **View card** / **I hold two of these** (asks for a different nickname) |
| Wrong variant chosen earlier | Card details → **Change variant** | If no recorded purchases use this card: swap it. Otherwise: "Apply to your 3 past purchases too?" → Yes recalculates their expected rewards (new versions, old ones kept) / No keeps the history and adds the new variant as a separate card |
| Remove a card | Confirm sheet: "Remove Regalia from your cards? Past purchases keep their records." | `DELETE /me/cards/{id}` (status REMOVED) |
| Offline / API error | Inline "Couldn't load cards. Retry" | Retry |

**Rules:** no card images or logos in the MVP ([Legal review] L11). There is no "default card" setting, which would be a wallet feature. See **D3**.

---

### Feature 2: Smart Purchase Optimizer [MVP]

**Purpose:** rank the user's cards for one purchase. **Pillar:** PREDICT.
**Entry points:** the Compare tab (**S06**) · the Home quick-compare bar (merchant + amount → S06 prefilled) · the global "+" action · "Compare again" from history · "See how other cards would have done" from Insights [P3].

**Main flow**

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| 1 | Opens Compare | **S06 Smart Purchase** | All held cards preselected as chips. Date defaults to today. Payment type defaults to "Full payment" | 2 |
| 2 | *(Optional)* types the product name "iPhone 18 Pro Max" | S06 | Product name is stored for history. It suggests a category chip ("Smartphones?") from a keyword list. **The user confirms the category** | 3 |
| 2a | *(Optional)* pastes a link | S06 | The domain is parsed **locally**: amazon.in → merchant "Amazon" chip + "Link recognised: Amazon.in. We don't read prices from links. Please enter the price." Only the domain is sent to the server | 3 |
| 3 | Picks or confirms the merchant "Amazon" | S06 | `GET /merchants?q=` type-ahead. "Other shop" → category picker | 4 |
| 4 | Enters amount ₹1,50,000 | S06 | Indian grouping as they type. Hint: "Price after coupons, before card offers" | 5 |
| 5 | Reviews cards (untick any) and payment type (Full / No-cost EMI · 6 months, shown only if a selected card has EMI terms modelled) | S06 | n/a | 6 |
| 6 | *(Optional)* **"I see a card offer at checkout"** → adds bank, amount/percent, minimum, payment type | S06 → offer sheet | Saved as a private, unverified offer that expires automatically | 7 |
| 7 | Taps **Compare** | **S07 Calculating** (inline skeleton; usually under 1 s) | `POST /optimizations`. The engine evaluates rules, offers, caps, exclusions, fees, valuation, rankings and the sensitivity check | 8 |
| 8 | Reads results | **S08 Results** | Decision-critical questions banner (if any) → ranking tabs → option cards → not-ranked list → offers summary → disclaimer | 9 |
| 9 | Answers "Are you an Amazon Prime member?" → Yes | S08 | `POST /optimizations/{id}/answers` → a new linked comparison. Results update with a "Results updated with your answer" toast. Offers "Remember this" | 10 |
| 10 | Opens **Why this card?** on the winner | **S09 Why this card?** panel | `GET …/options/{id}/trace` (lazy) | Back to S08 |
| 11 | *(P2 / MVP bridge)* After buying, taps **I bought this** | S15 Record purchase (prefilled) | See Feature 6 | n/a |

**What S08 shows for the worked example (EXPECTED values, Prime unknown)**

| Tab | #1 | #2 | #3 |
|---|---|---|---|
| **Lowest estimated effective cost** (default tab) | Regalia Gold ₹1,43,816 | Amazon Pay ICICI ₹1,45,500 | SimplyCLICK ₹1,48,125 |
| **Best immediate price** | Regalia Gold ₹1,45,000 | Amazon Pay ICICI ₹1,50,000 | SimplyCLICK ₹1,50,000 |
| **Highest reward value** | Amazon Pay ICICI ₹4,500 | SimplyCLICK ₹1,875 | Regalia Gold ₹1,184 |

The banner asks two questions because each one flips the winner: **"Are you an Amazon Prime member?"** and **"Have you already used the HDFC ₹5,000 iPhone offer on this card?"**

**Required scenarios**

| Scenario | What the user sees | Next action |
|---|---|---|
| **Supported URL** (domain recognised) | Merchant chip filled. "We recognised Amazon.in. Enter the price you see." [P4: "Price from {source} at {time}, please confirm"] | Enter price |
| **URL not recognised** | "We couldn't recognise this shop. Choose it from the list, or pick a category." The link is discarded | Pick merchant / category |
| Shortened link (amzn.to, bit.ly) | "Short links can't be checked. Paste the full link or choose the shop." | Same |
| **Manual entry** | The normal path. Merchant + amount are the only required fields | Compare |
| **No cards selected / none held** | The Compare button is disabled, with: "Add the cards you hold to compare them." [Add cards] · "Or compare popular cards" (catalogue picker) | Add cards |
| **No eligible offer** | Offers strip: "No verified card offers for Amazon today. Seen one at checkout? [Add it]" | Add an offer or continue |
| **Offer expired** | Expired offers aren't used. If the user's own offer expired: "The offer you added ended on 5 Dec. It wasn't used." | Edit / remove the offer |
| **Two cards nearly identical** (difference < max(₹100, 0.1% of price)) | Both get a **Practically equal** badge, and the tab header says "No clear winner. Difference ₹42" | Choose by convenience. Open the breakdown |
| **Eligibility uncertain** (e.g. MCC-dependent bonus) | Confidence **Low**, a range bar "₹1,46,100 – ₹1,44,300", and the text "Depends on how the shop's bank classifies the payment" | Read Why. No question shown (the user can't know) |
| **Cap may already be used** (unrecorded spending) | Assumption line: "Assumes you haven't used this month's 5X cap. [I have, about ___ points]" | Answer → re-run |
| **Card not supported for this date** (e.g. a past date before verified rules) | Listed under "Not ranked": "No verified rules for this date" | Change the date |
| **No card earns anything** (e.g. wallet top-up) | Header: "None of your cards earn rewards on this." Tab default switches to Best immediate price: "Card B avoids the ₹118 fee" | n/a |
| **User changes the amount** | **Edit purchase** sheet → re-run → a new comparison linked to the old one ("Updated from ₹1,50,000") | n/a |
| **Engine unavailable for one card** | That card shows "Temporarily unavailable". The others are ranked. The banner never shows a guessed number | Retry later |
| **Rate limit** (anonymous) | "You've run many comparisons. Sign in to continue." | Sign in |

**Rules:**
- Three separate numbers are always shown. There is never a single "savings" headline.
- A winner is never highlighted while a decision-critical question is unanswered, unless the user dismisses the banner with "I'm not sure".
- The disclaimer is always visible: "Estimates based on published card terms and the details you gave. Your bank determines the final rewards."

See **D4**.

---

### Feature 3: Real Reward-Point Valuation Engine [MVP]

**Purpose:** show what points are realistically worth, and why. **Pillar:** PREDICT (and VERIFY when valuing differences).
**Entry points:** the points figure on any option ("3,625 pts ≈ ₹1,184 · how?") · Card details → "Points value" · Settings → How I redeem points · a reward check report (value of a difference) [P2].

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| 1 | Taps "≈ ₹1,184 · how?" on Regalia Gold | **S10 Points value** sheet | Uses the redemption options from the rule version in the trace | 2 |
| 2 | Reads the options list | S10 | Each row shows method, ₹ value for these points, net ₹/point, conditions (fees, minimums, caps, limits), availability, and a "Used in your results" tag | 3 |
| 3 | Taps **Change how I redeem** | S10 → profile selector | Options: Cash-like (conservative) · Vouchers & products (practical, default) · Travel bookings · Pick one method | 4 |
| 4 | Picks "Travel bookings" and taps **Use for HDFC points** | S10 | `PUT /me/valuation-preferences`. Re-runs the current comparison | S08 with toast "Results updated: points valued for travel bookings" |

**What S10 shows (3,625 Regalia Gold points)**

| Method | Value | Conditions shown |
|---|---|---|
| Statement credit | ₹459 | "HDFC's page lists both ₹0.20 and ₹0.15 per point. We use the lower until confirmed." Fee ₹99 + GST per redemption |
| **Vouchers & products** (used) | **₹1,184** | "Up to ₹0.35 per point, depending on the voucher." Fee ₹99 + GST |
| Flights & hotels via HDFC's portal | ₹1,728 | Max 70% of a booking. Max 50,000 points a month |
| Exclusive Gold Catalogue | up to ₹2,272 | "Limited selection. Not used in results by default" |

Footer: "Actual value depends on HDFC Bank's redemption terms (verified 20 Nov 2026). Fees are spread over a typical 5,000-point redemption."

**States:**
- *Below the minimum redemption*: "You need at least N points to redeem this way."
- *Merchant balance* (Amazon Pay ICICI): one row, "₹4,500 as Amazon Pay balance (usable on Amazon only)".
- *Suspended method*: shown greyed with "Currently unavailable".
- *No method available*: "No redemption method is currently available. Points valued at ₹0", with confidence Low.
- *Custom value above the documented maximum*: "Capped at ₹0.65 (highest documented value)".

See **D5**.

---

### Feature 4: Reward Leakage Detection, shown in the UI as "Reward check" [P2]

**Purpose:** compare expected with actual rewards and explain any difference without blaming anyone. **Pillar:** VERIFY.
**Entry points:** the Rewards tab (**S17**): "Needs your input" / "Ready to check" · purchase detail (**S18**): "Enter rewards received" · reminder email/notification (deep link) · "Enter statement total" (**S21**).

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| 1 | Opens Rewards | **S17 Rewards hub** | Summary strip per card: expected vs received in the selected period (in each card's own unit). Queue: needs input · rewards due · awaiting · checked | 2 |
| 2 | Taps "Myntra · ₹3,200 · Regalia · rewards due" | **S18 Purchase detail** | Expected 400 points (80 base + 320 bonus) by 15 Jan 2027, rule v5. Timeline | 3 |
| 3 | Taps **Enter rewards received** | **S19 Enter rewards** sheet | Fields: points received (250), date credited, optional split (base/bonus), "Has this purchase been refunded?" (No) | 4 |
| 4 | Submits | S19 → **S20 Reward check** | `POST /transactions/{id}/actual-rewards` → reconciliation | 5 |
| 5 | Reads the verdict | S20 | **"Need one more detail"**: "You received 250 points; we expected 400." The question: "Did you spend about ₹48,400 or more at Myntra, Nykaa, Reliance Digital or M&S with this card earlier in December?" "What we checked: monthly 5X cap · excluded categories · rounding · rule changes · refunds" | 6 |
| 6a | Answers **Yes** | S20 | `POST /reconciliations/{id}/answers` | **Difference explained**: "The monthly 5X cap was reached." Tip: "Record those purchases to make future predictions exact" |
| 6b | Answers **No** | S20 | Same | **Difference requiring investigation** + a copyable bank query template + "Mark as resolved" later |
| 6c | Answers **Not sure** | S20 | Same | Stays at "Need more information". Most likely cause shown |
| 7 | *(Later)* The bank credits 150 more points → enters an additional credit | S19 | New actual entry → reconciliation re-run | **Matched** |

**Status labels (UI) ↔ engine statuses**

| UI label | Engine status | Colour / icon (never red for "unexplained") |
|---|---|---|
| Awaiting rewards · expected by {date} | AWAITING_REWARDS | Neutral clock |
| Rewards due: did they arrive? | AWAITING_REWARDS + overdue | Amber clock |
| Matched | MATCHED | Green check |
| Difference explained | EXPLAINED_DIFFERENCE | Blue info |
| Need more information | INSUFFICIENT_INFORMATION | Amber question mark |
| Difference requiring investigation | NEEDS_INVESTIGATION | Amber magnifier |
| Refunded: no rewards expected | INVALIDATED_BY_REFUND | Grey |

**Alternative paths**

| Case | Behaviour |
|---|---|
| Only the statement total is known | **S21**: choose card + statement end date, then enter total points. A group check across that cycle's purchases. Each purchase shows "Checked as part of your Jan statement" |
| Entered too early (window still open) and lower than expected | "Bonus points may still be on the way (expected by 15 Jan)." Status stays Awaiting |
| Wrong number entered | S20 → **Edit entry** / **Remove entry** → the check re-runs. The history shows the earlier verdict as replaced |
| More than expected | "You received more than we predicted. Possibly a promotion we don't track. Our team reviews these." (low-priority investigation) |
| Purchase later refunded | **Record refund** on S18 → full: "Refunded: no rewards expected. Points may be reversed." Partial: expected rewards are recalculated and the check re-runs |
| Rules corrected after the prediction | The purchase shows "We corrected this card's rules on {date}. Expected rewards updated from 400 to 375 (original kept for reference)" |

See **D7**.

---

### Feature 5: Explainable Recommendations ("Why this card?") [MVP]

**Purpose:** make every recommendation understandable and checkable. **Pillar:** PREDICT (also used in VERIFY).
**Entry points:** the "Why this card?" link on every option (S08) · "How we calculated expected rewards" on S18 [P2] · "What we checked" on S20 [P2].

**Panel structure (S09), top to bottom**

1. **Summary**, three sentences generated from the calculation. Example: "Regalia Gold gives the lowest estimated effective cost: ₹1,43,816. You pay ₹1,45,000 after HDFC's ₹5,000 instant discount (assuming you haven't used it on this card). You earn 3,625 points (5 per ₹200), worth about ₹1,184 as vouchers."
2. **The money**: Price ₹1,50,000 − Instant discount ₹5,000 + Fees ₹0 = **Pay now ₹1,45,000** · Cashback ₹0 · Points value ₹1,184 · **Effective cost ₹1,43,816**.
3. **Rewards considered**: each rule row with an applied/not-applied tick, the reason, and the source link. Example: "5X partner bonus: not applied (Amazon isn't a partner)".
4. **Offers**: applied / not applied, with the reason (expired, minimum not met, already used, not stackable).
5. **Caps and exclusions checked**: a list with ✓ (not triggered) / ⚠ (uncertain) / ✗ (triggered).
6. **Assumptions**: each with a **Change** control (re-runs).
7. **What could change this result**: from the sensitivity check, e.g. "If you're a Prime member, Amazon Pay ICICI becomes best (₹1,42,500)".
8. **Sources**: official document title, page, quote, **verified on** date, rule version, "Terms we don't model".
9. **Show full calculation**: the step-by-step receipt (L4).
10. Footer: "Calculated by CardMetric's rules engine from the card's published terms. Not financial advice. Your bank determines final rewards."

**AI's role:** in the MVP **no AI text**; the summary is a template. Later [P3], an optional "Summary written by AI from our calculation" appears **above** the template, with a label and an on/off toggle. Every number in it must match the calculation, or the template is shown instead. AI is never presented as the source of the numbers.

**States:**
- *Trace still loading*: skeleton.
- *Trace failed*: "Couldn't load the details. [Retry]". The L2 numbers remain visible.
- *Stale rules*: banner at the top of the panel, "Rules last verified 97 days ago".

---

### Feature 6: Transaction-to-Reward Tracking [P2] (MVP bridge: "I bought this", §16.3)

**Purpose:** record a completed purchase and lock its expected rewards. **Pillar:** VERIFY.
**Entry points:** **I bought this** on a result (prefilled) · Rewards → **Record purchase** (manual, **S15**) · Upload receipt [P4] (Feature 10).

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| 1 | Taps **I bought this** on Regalia Gold's option | **S15 Record purchase** (prefilled) | Merchant Amazon · amount ₹1,45,000 (payable) · date today · offer "₹5,000 HDFC discount: did you get it?" | 2 |
| 2 | **Confirms the card actually used.** The recommended card is preselected but highlighted: "Which card did you actually pay with?" | S15 | n/a | 3 |
| 3 | Adjusts the amount if the charge differed, then confirms the discount (Yes / No / different amount) | S15 | Validates: amount > 0, date not in the future, note has no card numbers | 4 |
| 4 | Taps **Save purchase** | S15 → **S16 Purchase saved** | `POST /transactions` (idempotent) → prediction with the rules valid on the purchase date | 5 |
| 5 | Reads "Saved. Expected rewards: 3,625 points by ~15 Jan 2027" and toggles **Remind me** (asks for REWARD_REMINDERS consent if it's off) | S16 | n/a | **View purchase** (S18) / **Done** (back to results) |

**Manual path (S15 empty):** card (required, **no default**) · merchant · amount charged · purchase date · payment type (Full / EMI) · optional note → Save.

**Purchase history (S17, "Purchases" tab):** list rows show merchant · date · card nickname · amount · expected rewards · status pill. Filters: card, status, date range. **No spending totals, budgets or category charts.**

**Transaction details (S18):** timeline · expected rewards with components and posting window · rule version + "Why" · actions: Enter rewards received · Record refund · Edit · Delete.

| Case | Behaviour |
|---|---|
| Paid with a **different card** than recommended | Recorded with the card used. Note: "Expected rewards calculated for SimplyCLICK, the card you used." The link to the comparison is kept |
| **Wrong amount** entered | **Edit** → new expected rewards (old version kept). If actual rewards exist, the check re-runs |
| Purchase date earlier than another purchase in the same cap month | Expected rewards of later purchases may change. Notice: "Updated expected rewards on 2 later purchases because of the monthly cap" |
| Duplicate save (double tap / retry) | The same purchase is returned (idempotency). No duplicate |
| Possible duplicate (same card, merchant, amount, date) | "Looks like you already recorded this. Save anyway?" |
| Rules changed between comparison and purchase | S16: "Rules for Regalia Gold changed on 15 May. Expected rewards use the new rules: 375, not 400" |
| No verified rules for the purchase date | Saved. Expected: "Can't calculate, no verified rules for this date". Reward check will show "Need more information" |

See **D6**.

---

### Feature 7: Smart Card Portfolio Analysis [P3]

**Purpose:** show how well the cards the user holds cover their recorded spending. It is not a budget. **Pillar:** OPTIMIZE.
**Entry point:** the Insights tab (**S23**). Monthly "Your insight is ready" (in-app; email only if opted in).

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| 1 | Opens Insights | **S23 Insights · Portfolio** | `GET /portfolio/insights?months=6`. **Data basis banner**: "Based on 41 purchases you recorded and your spending profile. Purchases you didn't record aren't included." Data sufficiency: Medium | 2 |
| 2 | Changes the date filter (3 / 6 / 12 months, or a custom range) | S23 | Recomputed (or cached snapshot) | 3 |
| 3 | Reads **Category coverage** | S23 | Per category: typical monthly spend · best card you hold · its return % · best available among supported cards · estimated yearly gap | 4 |
| 4 | Reads **Missed benefits on cards you already hold** | S23 | "On 6 purchases, a card you already hold would have returned about ₹1,240 more." Each item links to "See comparison" | 5 |
| 5 | Reads **Card usage** (share of recorded purchases per card) and **Overlaps** ("SimplyCLICK and Amazon Pay ICICI both cover online shopping: here's when each wins") | S23 | n/a | 6 |
| 6 | Taps **Improve accuracy: add your typical monthly spend** | **S24 Spending profile** sheet | `PUT /me/spend-profile` (rough amounts per category, all optional) | S23 updated |

**States:**
- *Fewer than 5 recorded purchases and no profile*: "Not enough information yet" + [Add spending profile] + [Record purchases]. No charts are shown.
- *Data sufficiency Low*: insights labelled "Early estimate".
- *A category with spending but no rewarding card*: "Weak coverage" tag + link to the Advisor if it has a suggestion.
- *All covered*: "Your cards cover your recorded spending well."

**Rules:** amounts appear only to explain *coverage*. No "you spent too much", no budgets, no month-over-month spending trend charts. See **D8**.

---

### Feature 8: AI Card Fit Advisor [P3]

**Purpose:** say honestly whether another card would add meaningful net value. **Pillar:** OPTIMIZE.
**Entry point:** Insights → **Card Advisor** tab (**S25**). A monthly run. No push notification for new-card suggestions unless the user opts in to the monthly digest.

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| 1 | Opens Card Advisor | **S25 Advisor inbox** | `GET /advisor/recommendations`. Latest verdict first | 2 |
| 2a | Sees **"You're well covered"** (NO_CHANGE) | S25 | Explanation: "The best card we found would add about ₹620 a year after fees, below our ₹1,500 threshold." | Done |
| 2b | Sees **"A travel card could add about ₹6,200 a year"** (ADD_CARD) | S25 | n/a | 3 |
| 3 | Opens it | **S26 Suggestion detail** | Verdict · net benefit breakdown (new rewards − rewards you'd lose on current cards − annual fee if not waived − joining fee) · confidence · data basis · **existing vs suggested** comparison by category · fees and waiver condition · the issuer's published eligibility criteria ("We don't check your eligibility") · "Terms we don't model" | 4 |
| 4a | **Save** | S26 | Status SAVED | Inbox |
| 4b | **Dismiss** + reason (not interested · don't want more credit · already have it · data seems wrong) | S26 | Status DISMISSED + feedback. 90-day cooldown for this card | Inbox |
| 4c | Taps **Card details** | Public card page (S32) | n/a | Back |
| 4d | Taps **Opens HDFC Bank's website** (product / terms / apply) | Interstitial: "You're leaving CardMetric. We don't earn anything if you apply." (only while that's true) | Opens a new tab | Optional **Mark as applied** (ACTED) |

**States:**
- *Not enough data*: "We need a few months of purchases or your spending profile to advise you." [Add spending profile]
- *Candidate rules incomplete or stale*: the candidate is excluded. If none remain: NO_CHANGE with "We couldn't evaluate some cards (rules being updated)."
- *Official apply link missing*: show the T&C link only.

**Rules:**
- At most **one active add-card suggestion** at a time.
- No urgency language, no "limited time".
- Always show the fee and the rewards lost on current cards.
- Never rank by commission. See **D9**.

---

### Feature 9: Verified Card Knowledge Base [MVP] (user-facing) + [Admin]

**User-facing purpose:** let users see what CardMetric knows about a card, and how fresh it is.
**Entry points:** Card details (S14) from My Cards · the public card page (S32) from the catalogue, Advisor or search · "Rules used" links in Why / reward checks.

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| 1 | Opens Regalia Gold details | **S14 Card details** | Summary by topic: Earning · Partner bonuses · Caps · Not eligible for rewards · Fees & waiver · Redeeming points · Terms we don't model · **Verified on 20 Nov 2026** · Sources (official links) | 2 |
| 2 | Taps **Version history** | S14 → history | "15 May 2026: 4 points per ₹150 → 5 points per ₹200 (source: HDFC notice)". Earlier versions listed with their validity dates | 3 |
| 3 | Taps **Report an issue with this information** | Sheet | Free text + optional link to the bank page (Luhn check: no card numbers) → admin feedback queue | Toast "Thanks. Our team will check it against HDFC's documents." |
| 4 | *(Card holder)* Edits nickname / statement day / **Change variant** | S14 settings | `PATCH /me/cards/{id}` | n/a |

The admin workflow (official source → approved rule) is in **Section 13** and **D11**. **No rule reaches users until a second person approves it.** Users see only published versions.

---

### Feature 10: Receipt Intelligence [P4]

**Purpose:** fill the Record purchase form faster from a receipt. **Pillar:** VERIFY (input convenience).
**Entry points:** Record purchase (S15) → **Upload receipt** · the "+" action → Upload receipt.

| # | User action | Screen | System response | Next |
|---|---|---|---|---|
| 1 | Taps **Upload receipt** (first time) | Consent sheet | "We'll read the merchant, date, amount and items. The image is deleted after reading unless you choose to keep it." Turn on RECEIPT_PROCESSING | 2 |
| 2 | Takes a photo / picks an image or PDF | **S27 Upload receipt** | Client checks: type (JPG/PNG/HEIC/PDF), size ≤ 10 MB | 3 |
| 3 | n/a | **S28 Reading receipt** (progress; usually under 20 s) | Upload → validation (type sniffing, malware scan, re-encode) → extraction | 4 |
| 4 | Reviews the extracted fields | **S29 Check details** | Merchant, date, total, items, each editable. Low-confidence fields highlighted ("Please check"). **The card field is empty and required: "Which card did you pay with? A receipt can't tell us."** | 5 |
| 5 | Selects the card, corrects any field, taps **Save purchase** | S29 → S16 Purchase saved | `POST /transactions` (source = receipt). Image deleted (default) | S18 |

| Failure / state | What the user sees | Next |
|---|---|---|
| Unsupported file type | "We can read JPG, PNG, HEIC or PDF." | Pick another |
| Too large | "Files up to 10 MB." | Pick another / retake |
| Not a receipt (OCR finds no total or merchant) | "This doesn't look like a receipt." | Retake / **Enter manually** |
| Blurry / OCR failure | "We couldn't read this receipt clearly." Shows any fields it did read | **Enter manually** (prefilled with what was read) / Retake |
| Several totals found | "We found more than one total. Which did you pay?" (choice) | Choose |
| Date missing | The date field is empty and required | Enter date |
| Processing timeout | "Taking longer than usual. We'll keep trying." (60 s) → failure state | Retry / Enter manually |
| Possible duplicate | "Looks like you already recorded this purchase on 10 Dec." | View existing / Save anyway |
| Consent withdrawn | Upload button replaced by "Turn on receipt reading in Settings" | Settings |

**Rules:** never infer the card, the MCC or the rewards from a receipt. Nothing is saved until the user confirms. See **D10**.
