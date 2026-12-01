# Part 13: Frontend Architecture and UI

Covers section 19.

---

## 19. Frontend Architecture

### 19.1 UX principles

1. **The first screen is a question, not a wallet:** "What are you about to buy?" Cards appear only as small chips, never as a gallery of card images.
2. **Separate numbers, never one "savings" figure.** Every result shows *Payable now · Cashback · Points (₹ value) · Fees · Effective cost*.
3. **Uncertainty is visible:** confidence badge, "depends on" questions, worst/best range, "verified N days ago".
4. **Every number can be explained:** "How we calculated this" opens the trace as a receipt with sources.
5. **The loop closes on its own:** "I bought this" → reminder → "What did you get?" → verdict.
6. **Mobile-first.** Most decisions happen on a phone at checkout. Indian number formatting (₹1,45,000). Accessible (WCAG 2.2 AA). English first, with copy kept in message files for Hindi and other languages later.

### 19.2 Screens

> **Superseded for UX detail by the [user-flow specification](../user-flows/README.md) (v1.0).** That spec defines the final navigation (Home · Compare · Rewards · Insights + a "You" menu holding My Cards and Settings), the screen inventory S01–S32 / A01–A11, the UI labels, and every state. Route changes: the user's cards are at `/cards/mine`, and `/cards` + `/cards/[slug]` are the public catalogue. The summaries below remain as the architecture-level view.

#### 1. Home / Intelligence Dashboard (`/home`)

| Aspect | Detail |
|---|---|
| Purpose | Start a decision fast. Surface what needs the user's attention |
| Components | `QuickOptimizeBar` (merchant + amount → optimizer), `VerificationQueueCard` (awaiting / overdue / needs answer), `RecentDecisionsList`, `RulesChangedNotice` (devaluations affecting held cards), `InsightTeaser` (one portfolio insight) |
| Actions | Start a comparison. Open a pending verification. Dismiss a notice |
| APIs | `GET /verification/queue`, `GET /optimizations?limit=5`, `GET /portfolio/insights` (cached), notices |
| Data | Counts of pending verifications, last 5 decisions with winner and effective cost, rule changes |

```text
┌──────────────────────────────────────────────┐
│  What are you about to buy?                  │
│  [ Merchant: Amazon ▾ ] [ ₹ 1,50,000 ] [Go →]│
├──────────────────────────────────────────────┤
│  ⏳ 2 purchases waiting for rewards          │
│  ❓ 1 check needs your answer          [Open]│
├──────────────────────────────────────────────┤
│  Recent decisions                            │
│  iPhone · Amazon · Regalia · ₹1,43,816 eff.  │
│  Jacket · Myntra · Regalia · verified ✓      │
├──────────────────────────────────────────────┤
│  ⚠ Regalia Gold now earns 5 pts/₹200         │
└──────────────────────────────────────────────┘
```

#### 2. Smart Purchase Optimizer (`/optimize`)

| Aspect | Detail |
|---|---|
| Purpose | Capture the purchase precisely enough to calculate |
| Components | `MerchantCombobox` (alias search, "Other merchant" + category), `AmountInput` (lakh grouping, decimal string), `ProductCategoryChips`, `DatePicker` (default today), `PaymentModeSelector` (Full / No-cost EMI tenure), `CardChipsSelector` (all held cards preselected), `AssertedOfferForm` ("I see an offer at checkout"), `UrlField` (domain only, with a note "we don't open links") |
| Actions | Fill the form and submit. Add an asserted offer |
| APIs | `GET /merchants?q=`, `GET /me/cards`, `POST /me/asserted-offers`, `POST /optimizations` |
| Data | Merchant suggestions, held cards, verified offers for the merchant today (preview) |

The form state lives in **URL search params**, so the back button and sharing work, and the page can be reloaded without losing input.

#### 3. Card Selection (`/cards`)

| Aspect | Detail |
|---|---|
| Purpose | Tell the engine which card variants the user holds (an input, not the product) |
| Components | `IssuerFilter`, `CardSearch`, `VariantPicker` (shows the network, because variants differ), `HeldCardRow` (nickname, statement day, rules freshness, confidence), `RemoveCardDialog` |
| Actions | Add, edit, remove |
| APIs | `GET /catalog/cards`, `GET/POST/PATCH/DELETE /me/cards` |
| Data | Card name, issuer, network, rules last verified, unmodelled terms count. **No card images, numbers, limits or balances** |

#### 4. Purchase Comparison Results (`/optimize/[id]`)

| Aspect | Detail |
|---|---|
| Purpose | The decision |
| Components | `DecisionCriticalBanner` (questions that change the winner, with inline Yes/No → re-run), `RankingTabs` (Lowest effective cost · Lowest payable now · Highest rewards), `OptionCard` (money breakdown, confidence, offers applied, assumptions), `RangeBar` (worst–expected–best), `TraceDrawer` (receipt view: steps, sources, quotes), `SourceBadge`, `FreshnessBadge`, `NotRankedList` (unsupported/ineligible with reasons), `IBoughtThisButton` |
| Actions | Answer questions. Switch ranking. Change the valuation profile. Open a trace. Record the purchase |
| APIs | `GET /optimizations/{id}`, `GET /optimizations/{id}/options/{opt}/trace`, `POST /optimizations/{id}/answers` |
| Data | Section 12.6 response |

```text
┌──────────────────────────────────────────────────────┐
│ ❓ Are you an Amazon Prime member?     [Yes] [No]    │
│    If yes, Amazon Pay ICICI becomes the best choice. │
├──────────────────────────────────────────────────────┤
│ [Lowest effective cost] [Pay least now] [Most rewards]│
├──────────────────────────────────────────────────────┤
│ 1  Regalia Gold                         MEDIUM ●●○   │
│    Pay now        ₹1,45,000  (₹5,000 HDFC offer)     │
│    Points         3,625  ≈ ₹1,184 (vouchers)         │
│    Cashback       —        Fees  —                   │
│    Effective cost ₹1,43,816   range ₹1,43,816–1,48,775│
│    Assumes you haven't used this offer yet.  [Change]│
│    How we calculated this ›   Rules verified 20 Nov  │
│                                 [I bought this ✓]    │
├──────────────────────────────────────────────────────┤
│ 2  Amazon Pay ICICI  ₹1,45,500 eff.  (₹7,500 if Prime)│
│ 3  SimplyCLICK       ₹1,48,125 eff.                  │
└──────────────────────────────────────────────────────┘
```

#### 5. Purchase History (`/purchases`)

| Aspect | Detail |
|---|---|
| Purpose | Recorded purchases with their verification status (not an expense tracker) |
| Components | `PurchaseList` (filter by card and status), `StatusPill`, `AddPurchaseButton` (manual entry) |
| Actions | Open, edit or delete a purchase. Record a refund |
| APIs | `GET /transactions`, `PATCH/DELETE /transactions/{id}`, `POST /transactions/{id}/adjustments` |
| Data | Date, merchant, card, amount, expected rewards, status. No category budgets or charts of spending |

#### 6. Reward Verification (`/purchases/[id]` and `/verify`)

| Aspect | Detail |
|---|---|
| Purpose | Close the loop: expected vs actual, with an explanation |
| Components | `ExpectedRewardsCard` (components + posting window + rule version), `RuleChangeNotice` (if the rules at purchase differ from recommendation time), `ActualRewardForm` (quantity, date, components optional, "no refunds" checkbox), `StatementRewardForm`, `ReconciliationReport` (headline, cause, what we checked, sources), `PendingQuestion`, `BankQueryTemplate` (copy button) |
| Actions | Enter actual rewards. Answer questions. Copy the bank query |
| APIs | `GET /transactions/{id}`, `GET /transactions/{id}/predictions`, `POST /transactions/{id}/actual-rewards`, `GET /transactions/{id}/reconciliation`, `POST /reconciliations/{id}/answers`, `POST /statement-rewards` |
| Data | Section 15.13 |

```text
┌──────────────────────────────────────────────┐
│ Myntra · ₹3,200 · Regalia Gold · 10 Dec 2026 │
│ Expected 400 pts  (80 base + 320 5X bonus)   │
│ You entered 250 pts                          │
│ ─────────────────────────────────────────────│
│ We need one detail:                          │
│ Did you spend ~₹48,400+ at Myntra, Nykaa,    │
│ Reliance Digital or M&S earlier in December? │
│      [Yes]   [No]   [Not sure]               │
│ Why we ask: the 5X bonus is capped at 5,000  │
│ points a month; that cap would explain this. │
│ We checked: cap ✓ exclusions ✓ rounding ✓    │
│ rule changes ✓ refunds ✓                     │
└──────────────────────────────────────────────┘
```

#### 7. Portfolio Insights (`/insights`)

| Aspect | Detail |
|---|---|
| Purpose | How well the user's cards cover how they spend |
| Components | `DataSufficiencyNotice`, `SpendProfileEditor` (declared monthly spend per category), `CategoryCoverageTable` (spend, best card held, return %, gap ₹/yr), `OverlapList`, `CardUsageShare` |
| Actions | Edit the spend profile. Open a category to see the comparison |
| APIs | `GET /portfolio/insights`, `GET/PUT /me/spend-profile` |
| Data | Section 12.6 portfolio example. Charts are restrained: one bar chart of category gaps at most |

#### 8. Card Advisor Inbox (`/advisor`)

| Aspect | Detail |
|---|---|
| Purpose | Rare, honest suggestions, including "no change" |
| Components | `RecommendationCard` (net benefit breakdown: new rewards − lost rewards − fees), `ConfidenceBadge`, `OfficialLinks` (apply page + T&C, clearly labelled as official bank pages), `DismissButton` with reason |
| Actions | Read, dismiss or mark as acted on |
| APIs | `GET /advisor/recommendations`, `POST /advisor/recommendations/{id}/feedback` |
| Data | Net benefit, assumptions, data basis. Statement: "We don't earn commissions from these recommendations" (only while true) |

#### 9. Settings and Privacy (`/settings`)

| Aspect | Detail |
|---|---|
| Purpose | Control |
| Components | `ConsentToggles` (one per purpose, with what each does), `ValuationPreferences`, `FactsEditor` (Prime etc.), `ExportDataButton`, `DeleteAccountFlow` (explains what is deleted, what is retained and why, the undo window), `PrivacyNoticeViewer` (versioned), `GrievanceForm`, `DpoContact` |
| APIs | `/me/*` endpoints |

#### 10. Internal Card Rules Admin Panel (`/admin/...`)

| Screen | Components | APIs |
|---|---|---|
| Source registry | `SourceWatchTable` (status, last change, fetch policy, terms review), `UploadDocument` | `/admin/source-watches`, `/admin/source-documents` |
| Document viewer | `PdfViewer` with quote highlights, `TextDiffView` | `/admin/source-documents/{id}`, `/diff` |
| Extraction review | `CandidateList` (GREEN/AMBER/RED), `CandidateEditor`, `QuoteHighlighter` | `/admin/extractions/{id}`, `/admin/extraction-candidates/{id}` |
| Rule version editor | `RuleTable` by `rule_key`, `ConditionBuilder` (typed per DSL condition), `CapEditor`, `RedemptionEditor`, `UnmodelledTermsEditor`, `CitationPicker` | `/admin/rule-versions/{id}`, `/content` |
| Review and publish | `VersionDiff`, `ImpactReport` (golden deltas, affected users), `ApproveRejectBar` (disabled for the author), `PublishDialog` (validity dates, step-up auth) | `/approve`, `/impact`, `/publish` |
| Offers | `OfferEditor`, `CompatibilityMatrix` | `/admin/offers`, `/admin/offer-compatibility` |
| Golden scenarios | `ScenarioEditor` (inputs + hand-verified expected outputs), `RunResults` | `/admin/golden-scenarios`, `/admin/golden-runs` |
| Audit | `AuditLogTable` (filter by entity) | `/admin/audit-logs` |

### 19.3 Component structure

```text
apps/web/
├── app/
│   ├── (public)/                     # landing, /cards/[slug] (SSR, SEO), privacy notice
│   ├── (app)/                        # authenticated shell (client-side auth guard + registration gate)
│   │   ├── home/ optimize/ optimize/[id]/ cards/ purchases/ purchases/[id]/ verify/
│   │   └── insights/ advisor/ settings/
│   └── admin/                        # separate auth realm (admin tenant, MFA) + role-gated layouts
├── components/
│   ├── ui/                           # shadcn/ui primitives (Button, Dialog, Tabs, Combobox…)
│   ├── money/                        # Money, PointsValue, RangeBar (format decimal strings; no arithmetic)
│   ├── optimizer/                    # MerchantCombobox, AmountInput, PaymentModeSelector, AssertedOfferForm
│   ├── results/                      # RankingTabs, OptionCard, DecisionCriticalBanner, TraceDrawer, SourceBadge
│   ├── verification/                 # ExpectedRewardsCard, ActualRewardForm, ReconciliationReport, BankQueryTemplate
│   ├── insights/  advisor/  privacy/
│   └── admin/                        # RuleTable, ConditionBuilder, VersionDiff, QuoteHighlighter, PdfViewer
├── lib/
│   ├── api/                          # re-export of packages/api-client + TanStack Query hooks per resource
│   ├── auth/                         # IdP SDK wrapper, token provider for the API client
│   ├── money.ts                      # formatINR(decimalString), compact lakh/crore display
│   └── flags.ts                      # feature flags from /config
└── messages/                         # copy strings (en; hi later)
```

### 19.4 State management and data fetching

| State | Where | Why |
|---|---|---|
| Server data (cards, results, transactions, reconciliation) | **TanStack Query** with query keys per resource. Mutations invalidate exactly what they change (e.g. recording actual rewards invalidates `transaction/{id}`, `verification/queue`) | Caching, retries (GET only), background refresh |
| Optimizer form | URL search params + react-hook-form | Shareable, survives reloads |
| UI state (drawers, tabs) | Local component state | Simple |
| Auth | IdP SDK. The token is passed to the generated client through a fetch interceptor | n/a |
| Global store (Redux/Zustand) | **Not needed** | Avoids duplicating server state |

- **Rendering:** public catalogue pages are server-rendered (SEO, cacheable, no user data). Authenticated pages are client components behind an auth guard. **Personal data is never cached at the CDN.** API responses carry `Cache-Control: private, no-store`.
- **Money handling in the browser:** values arrive as decimal strings and are formatted with `Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR' })`. **No arithmetic on money in the frontend.** Any derived figure (e.g. a difference) comes from the API. An ESLint rule flags `parseFloat`/`Number()` on fields typed as money.
- **Errors:** problem+json `code` values map to friendly messages. `SENSITIVE_DATA_DETECTED` shows "We never need card numbers".
- **Performance:** route-level code splitting. The trace drawer and admin PDF viewer load lazily.
