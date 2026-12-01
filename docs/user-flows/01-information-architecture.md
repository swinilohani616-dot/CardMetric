# Part 1: Information Architecture, Sitemap, Navigation, High-Level Journey

Covers sections 4–7. The Mermaid versions of the sitemap (D12) and overall journey (D1) are in [04-journeys-and-diagrams.md](04-journeys-and-diagrams.md).

---

## 4. Information Architecture

### 4.1 The objects users work with

```text
Card (one I hold) ─┐
                   ├─► Comparison (a purchase I'm considering) ─► Option (card × payment type × offers)
Offer (verified or │                                               └─► "Why this card?" (explanation)
 one I typed) ─────┘                                               └─► Points value (valuation)
Comparison ─► Purchase (I bought it) ─► Expected rewards ─► Actual rewards ─► Reward check (verdict)
Purchases (+ my spending profile) ─► Insights (coverage, missed benefits) ─► Card suggestion (or "no change")
Card info (public) ◄── verified rules, sources, version history (maintained by analysts)
```

| Object | What the UI calls it | Created by | Lives in | Phase |
|---|---|---|---|---|
| User card | "My cards" | User (search + add) | You → My Cards | MVP |
| Card info | "Card details" | Analysts (verified rules) | Card detail, public card page | MVP |
| Comparison | "Comparison" | User (Smart Purchase) | Compare → history | MVP |
| Option | Result row | Engine | Results | MVP |
| Explanation | "Why this card?" | Engine (from the calculation) | Panel on every option | MVP |
| Valuation | "Points value" | Engine | Sheet from options and card details | MVP |
| User-entered offer | "Offer I can see at checkout" | User | Compare form | MVP |
| Purchase | "Purchase" | User (I bought this / Record purchase / receipt) | Rewards → Purchases | P2 (MVP bridge, §16.3) |
| Expected rewards | "Expected rewards" | Engine, locked at recording | Purchase detail | P2 |
| Actual rewards | "Actual rewards" | User | Purchase detail | P2 |
| Reward check | "Reward check" | Engine | Purchase detail, Rewards hub | P2 |
| Spending profile | "Your typical monthly spend" | User (optional) | Insights | P3 |
| Insight | "Insight" | Engine | Insights | P3 |
| Card suggestion | "Card Advisor" item | Engine | Insights → Card Advisor | P3 |
| Receipt | "Receipt" | User upload | Record purchase → Upload | P4 |

### 4.2 Progressive disclosure (four depth levels everywhere)

| Level | Shown | Example |
|---|---|---|
| L1 Verdict | One line + one number | "Use Regalia Gold: lowest estimated effective cost ₹1,43,816" |
| L2 Breakdown | The five money figures + confidence + up to two assumptions | Pay now ₹1,45,000 · Points 3,625 ≈ ₹1,184 · Cashback – · Fees – · Effective ₹1,43,816 · Medium confidence |
| L3 Why | Rules applied, offers, caps and exclusions checked, sources, "what could change this" | "Why this card?" panel |
| L4 Receipt | Every calculation step with formula, rule version and quote | "Show full calculation" inside the panel |

Users never have to go past L2 to act. L3/L4 are one tap away and always available.

### 4.3 UI vocabulary (use exactly these terms)

| Term (UI label) | Plain explanation shown in a tooltip | Never say |
|---|---|---|
| **Best immediate price** | "What you'll pay at checkout after instant discounts and any fees." | "Cheapest card" |
| **Highest reward value** | "Cashback plus the estimated rupee value of points you'll earn." | "Free money" |
| **Lowest estimated effective cost** | "What the purchase really costs you after the rewards you get back." | "You save ₹…" |
| **Expected rewards** | "What the card's published terms say this purchase should earn." | "Guaranteed rewards" |
| **Actual rewards** | "What your bank actually credited, as you entered it." | n/a |
| **Difference requiring investigation** | "Our model of the card's published terms doesn't explain this difference. It may be worth asking your bank." | "Bank error", "Leakage" |
| **Confidence: High / Medium / Low** | High: "Nothing uncertain affects this result." Medium: "Depends on a detail you can confirm." Low: "Depends on things nobody can know before paying, like how the shop's bank classifies the payment." | Percentages |
| **Points value** | "What these points are worth if you redeem them the way you've chosen." | "Points = ₹X" without a method |
| **Practically equal** | "These two options differ by less than ₹150 (0.1% of the price). Pick whichever is convenient." | "Winner" |
| **Verified on {date}** | "When our team last checked this card's rules against the bank's official documents." | n/a |
| **Terms we don't model** | "Conditions on this card our calculator doesn't include yet." | n/a |
| MCC | "Merchant category code: a label the shop's bank gives each payment. Some rewards depend on it. You usually can't see it until your statement." | Unexplained acronym |

---

## 5. Complete Application Sitemap

**Primary** = in the main navigation. **Secondary** = reached from a primary page or the "You" menu. **Nested** = a sheet, panel or step inside another page.

```text
PUBLIC (no account)
├── /                                   Landing                                   [MVP] primary
├── /how-it-works                       How it works + what we never ask for      [MVP] secondary
├── /cards                              Supported cards catalogue                 [MVP] secondary
│   └── /cards/[slug]                   Public card page (rules, sources, history)[MVP] nested
├── /compare (anonymous)                Try a comparison without an account       [MVP] secondary
├── /privacy  /terms                    Privacy notice (versioned), terms         [MVP] secondary
└── /sign-in                            Email code or Google sign-in              [MVP] secondary

APP (signed in)
├── /home                               Home (intelligence dashboard)             [MVP] PRIMARY
├── /optimize                           Compare: Smart Purchase form              [MVP] PRIMARY
│   ├── /optimize/[id]                  Comparison results                        [MVP] nested
│   │   ├── "Why this card?" panel      Explanation (L3) + full calculation (L4)  [MVP] nested
│   │   ├── "Points value" sheet        Valuation by redemption method            [MVP] nested
│   │   ├── "Edit purchase" sheet       Change amount/merchant/cards → re-run     [MVP] nested
│   │   └── "I bought this" sheet       Record from result                        [P2] (MVP bridge §16.3)
│   └── /optimize/history               Past comparisons                          [MVP] secondary
├── /purchases                          Rewards: purchases + reward checks        [P2] PRIMARY
│   ├── /purchases/new                  Record purchase (manual)                  [P2] secondary
│   │   └── /purchases/new/receipt      Upload receipt → review                   [P4] nested
│   ├── /purchases/[id]                 Purchase detail + timeline                [P2] nested
│   │   ├── "Enter rewards" sheet       Actual rewards                            [P2] nested
│   │   ├── Reward check report         Reconciliation verdict + questions        [P2] nested
│   │   └── "Refund" sheet              Refund / reversal                         [P2] nested
│   ├── /verify                         Reward checks queue (needs input/overdue) [P2] secondary (tab)
│   └── /purchases/statement            Enter statement total                     [P2] secondary
├── /insights                           Insights: portfolio                       [P3] PRIMARY
│   ├── "Spending profile" sheet        Typical monthly spend (optional)          [P3] nested
│   └── /advisor                        Card Advisor inbox (tab within Insights)  [P3] secondary
│       └── /advisor/[id]               Suggestion detail + comparison            [P3] nested
└── YOU MENU
    ├── /cards/mine                     My Cards                                  [MVP] secondary
    │   ├── "Add card" flow             Search → variant → preview → add          [MVP] nested
    │   └── /cards/mine/[id]            Card details (+ points value, settings)   [MVP] nested
    └── /settings                       Settings and Privacy                      [MVP] secondary
        ├── Privacy & consents          Per-purpose toggles                       [MVP]
        ├── How I redeem points         Valuation profile per program             [MVP]
        ├── Details that affect rewards e.g. Prime membership, statement dates    [MVP]
        ├── Notifications               Reminders, rule changes, digest           [MVP/P2]
        ├── Download my data            Export                                    [MVP]
        ├── Delete account              Deletion flow                             [MVP]
        └── Help & grievance            Contact, grievance form                   [MVP]

ADMIN (separate sign-in, MFA, role-gated)
├── /admin                              Work queues dashboard                     [Admin]
├── /admin/sources                      Source registry + upload                  [Admin]
│   └── /admin/sources/[doc]            Document viewer + diff + citations        [Admin]
├── /admin/extractions/[id]             AI extraction review                      [Admin, arch. Phase 2]
├── /admin/cards/[product]/versions     Rule versions list                        [Admin]
│   └── /admin/rule-versions/[id]       Editor → review → impact → publish        [Admin]
├── /admin/offers                       Offer curation                            [Admin]
├── /admin/merchants                    Merchants, channels, MCC evidence         [Admin]
├── /admin/golden                       Reference scenarios + runs                [Admin]
├── /admin/feedback                     User card requests and issue reports      [Admin]
└── /admin/audit                        Audit log                                 [Admin]
```

---

## 6. Main Navigation Structure

### 6.1 Evaluation of the suggested 8-item navigation

| Suggested item | Verdict | Reason |
|---|---|---|
| Dashboard / Home | **Keep** (primary) | The hub for "what needs me" |
| Smart Purchase | **Keep** as **Compare** (primary, plus a persistent quick action) | The #1 job. Must be one tap away everywhere |
| My Cards | **Move under "You"** | A main tab for cards makes it feel like a wallet. Cards are inputs. They're also reachable from the Compare form ("Manage cards") |
| Purchase History | **Merge** into **Rewards** | Purchases exist only to verify rewards. One place for the VERIFY pillar |
| Reward Intelligence | **Merge** into **Rewards** | Same job as above |
| Portfolio Insights | **Keep** as **Insights** (primary, P3) | The OPTIMIZE pillar |
| Card Advisor | **Nest** as a tab inside Insights | A primary tab for "get another card" creates pressure. The advisor is secondary by design |
| Settings and Privacy | **Move under "You"** | Standard pattern |

### 6.2 Final navigation

| Surface | MVP | P2 | P3+ |
|---|---|---|---|
| **Mobile bottom bar** | Home · **Compare** · You | Home · **Compare** · Rewards · You | Home · **Compare** · Rewards · Insights · You |
| **Desktop left sidebar** | Same items, plus a prominent **"Compare a purchase"** button at the top | Same | Same |
| **Quick action (+)** in the header (desktop) or Home (mobile) | Compare a purchase | + Record a purchase · Enter rewards received | + Upload receipt (P4) |
| **"You" menu** | My Cards · Settings & Privacy · Help · Sign out | Same | Same |
| **Badges** | n/a | Rewards shows the count of checks needing the user's input (never a red badge for marketing) | Insights: a dot when a new monthly insight is ready (no count) |

The nav grows by phase. A feature that isn't built never appears as a "coming soon" tab. At most there is one line on Home: "Reward checks are coming soon".

### 6.3 Cross-links (how features connect)

| From | To | Trigger |
|---|---|---|
| Compare form | My Cards → Add card | "Manage cards" link. Empty state "Add the cards you hold" |
| Results option | "Why this card?" panel | Every option card has the link |
| Results option | Points value sheet | Tapping the points value ("≈ ₹1,184 · how?") |
| Results option | Record purchase (prefilled) | "I bought this" [P2 / MVP bridge] |
| Results | Settings → Details that affect rewards | Answering a decision-critical question offers "Remember this for next time" |
| Purchase detail | Reward check report | After actual rewards are entered |
| Reward check | Card details → rule version | "Rules used: v5, verified on 20 Nov" |
| Insights → missed benefits | Compare (prefilled from that purchase) | "See how Card C would have done" |
| Card Advisor suggestion | Public card page / official bank site | "Card details" / "Opens HDFC Bank's website" |
| Home | Any pending item | The pending-items list |
| Rule-change notice (Home) | Card details → version history | "What changed" |

### 6.4 Navigation rules

- The **back** button always returns to the previous screen with its state. Compare form inputs live in the URL.
- **Sheets and panels** (Why, Points value, Enter rewards) close back to their parent without losing scroll position.
- **Deep links** from emails (reward reminders) open the specific purchase, with sign-in first if needed.
- There are **no dead ends**: every empty or error state offers at least one next action.

---

## 7. High-Level User Journey

### 7.1 The loop in plain language

1. **Discover.** Someone lands on CardMetric, reads the promise ("Know which card to use. Check you got your rewards."), and can **try a comparison without signing up**, choosing cards from the catalogue.
2. **Set up (about 1 minute).** They sign in with an email code or Google, accept the privacy notice and choose optional permissions, then add the cards they hold. Nothing else is asked.
3. **PREDICT.** Before buying, they open **Compare**, type the merchant and amount, and see three rankings. If an unknown would change the winner, the app asks exactly that question ("Are you a Prime member?"). "Why this card?" shows the maths and the sources.
4. **Buy elsewhere.** They pay on the merchant's site. CardMetric isn't involved.
5. **Record [P2].** They tap **"I bought this"**, confirm the card actually used and the amount, and CardMetric locks the expected rewards.
6. **VERIFY [P2].** Around the expected credit date, a reminder (if they allowed it) asks what was credited. They enter it and get a **reward check**: matched, explained, needs one more detail, or a difference requiring investigation, with a ready-to-send query for the bank.
7. **OPTIMIZE [P3].** Monthly, Insights shows how well their cards cover their recorded spending, where another card they *already hold* would have done better, and only occasionally a new-card suggestion, which is often "you're well covered".
8. **Repeat.** Each new purchase starts at step 3. The app gets more accurate as they answer questions and record purchases.

### 7.2 Life of one purchase (state timeline shown on the purchase detail screen)

```text
Compared ──► Purchased ──► Rewards expected by 15 Jan ──► Rewards entered ──► Checked: Matched / Explained / …
(optional)   (recorded)    (locked prediction, rule v5)    (user input)        (reward check)
                 │
                 └─► Refunded ──► "No rewards expected" (Invalidated by refund)
```

### 7.3 Diagram

See **D1: Complete application user journey** in [04-journeys-and-diagrams.md](04-journeys-and-diagrams.md#d1-complete-application-user-journey).
