# Part 5: Administrator Workflows, States, Edge Cases

Covers sections 13–15. Admin screens A01–A11 are specified in [03-screen-specifications.md](03-screen-specifications.md#admin). The governing rules are in architecture [§9.12](../architecture/04-database.md), [§16](../architecture/10-ai-architecture.md) and [§17](../architecture/11-data-ingestion.md).

---

## 13. Administrator Workflows

### 13.1 Roles

| Role | Can | Cannot |
|---|---|---|
| **Editor** (analyst) | Register sources, upload documents, create citations, run AI extraction, edit drafts, submit for review, curate draft offers and merchants | Approve their own drafts. Publish |
| **Reviewer** | Approve or reject drafts written by others, view impact reports, run reference scenarios, record re-verification | Approve their own drafts |
| **Publisher** | Set validity dates and publish approved versions/offers (with step-up sign-in) | Edit content |
| **Support** | Start a break-glass session for one user, with that user's consent code and a ticket | Browse user data otherwise |
| **Super-admin** | Manage admin accounts and roles | Bypass maker-checker |

**No admin role can see users' purchases, rewards or comparisons** outside a consented, time-boxed support session.

### 13.2 Work-queue priorities (A02)

| Queue | Priority rule | Target time ([Assumption]) |
|---|---|---|
| Source change detected | Number of users holding affected cards | Triage in 2 business days |
| Drafts awaiting review | Age | 3 business days |
| Offers expiring ≤ 3 days / sale events | Merchant volume | Same day |
| Stale cards (> 90 days since verification) | Holders | Weekly |
| User feedback (info issues, card requests) | Volume per card | Weekly |
| Reconciliation signals (repeated alternative-interpretation or unmodelled-promotion matches) | Count | Weekly |

### 13.3 Workflows

**W1: Onboard a new card**

| # | Actor | Action | Screen | Result |
|---|---|---|---|---|
| 1 | Editor | Creates the card product (issuer, family, variant, network, official URLs) | A06 (catalogue) | Product exists, **unsupported** (no published rules) |
| 2 | Editor | Registers the official sources (product page, reward T&C, fees/MITC) and checks the site's terms and robots rules | A03 | Source watches. Fetch policy set to automatic or manual |
| 3 | Editor | Uploads or fetches the documents. Creates citations, or runs AI extraction | A04 / A05 | Verified quotes |
| 4 | Editor | Builds draft v1: earning rules, conditions, caps, partner/MCC sets, exclusions, fees, redemption options, eligibility text, terms we don't model | A06 | Draft |
| 5 | Editor | Writes ≥ 8 reference scenarios by hand from the document | A10 | Scenarios |
| 6 | Reviewer | Verifies each rule against the source and runs the scenarios | A07 | Approve / reject |
| 7 | Publisher | Sets valid-from (the document's effective date) and publishes | A08 | Card becomes **supported**. Users who requested it are notified (if they consented) |

**W2: Respond to a detected source change.** See Journey F (Section 11) and D11. Key rule: the diff decides whether this is an **issuer change** (a new validity period) or **no material change** (record a re-verification only).

**W3: Review AI extraction**
1. Open the job (A05) and sort the candidates RED → AMBER → GREEN.
2. For each candidate, read the highlighted quote in the document, then accept, edit or reject it. A reason is required for a reject. RED candidates must be edited, and their quote re-verified.
3. Turn every ambiguity into either a recorded interpretation, with the alternative added as a term we don't model, or a question to raise with the issuer.
4. Accepted candidates populate the draft. The editor who accepts them is recorded as the **maker**.

**W4: Manual rule entry.** Same editor, without AI drafts. This is the default for the first cards, and the fallback whenever extraction fails.

**W5: Review and approve.** The reviewer sees a field-level diff by `rule_key`, the citations side by side, and the impact report: reference-scenario changes, number of holders, and open predictions in the new period. The Approve button is disabled for the draft's author. A rejection requires a comment and sends the draft back to DRAFT.

**W6: Publish.**
- The publisher chooses the validity:
  - **Valid from a past date** (late discovery): affected users see "Rules corrected" on their purchases.
  - **Today**.
  - **A future date** (an announced change): the old version stays in force until then.
- Optionally closes the previous version on that date.
- Step-up sign-in, then publish. The system writes the audit entry and refreshes caches. Holders see a Home notice if the change lowers their rewards.

**W7: Correction (our mistake).** Choose **Supersede** on the published version. This creates a correction draft for the **same validity**. It goes through the same review and publish steps. The old version stays queryable, and the predictions that used it remain unchanged, with a "corrected" note.

**W8: Quarterly re-verification.** Open stale cards → compare with the current official documents → **Confirm unchanged** (a re-verification record, no new version) or start W2.

**W9: Offer curation.**
1. Create the offer: merchant, eligible issuers/cards, benefit, maximum, minimum and its basis, validity, payment types, usage limit, effect on card rewards, and citation.
2. Record compatibility with other offers. Each pair needs its own source, and **a pair with no source is treated as not stackable**.
3. Review and publish.
4. Offers expire automatically. Withdrawing an offer early requires a reason.

**W10: Merchant and MCC evidence.**
- Maintain merchants, aliases and channels.
- Add MCC evidence with a confidence level (Confirmed / Likely / Possible) and its source type.
- Aggregated user-reported MCCs (from users who consented) are shown as counts only.

**W11: Feedback and signals**
- **"Request this card":** counts drive the onboarding order.
- **"Report an issue":** the analyst checks it against the source and either starts W7 or replies "verified as correct".
- **Advisor "data seems wrong":** check the candidate card and the user's spend-basis logic. No user data is shown, only aggregate patterns.
- **Reconciliation signals:** repeated alternative-cap-interpretation matches across users suggest the interpretation is wrong, so start W7.

**W12: The source can't be verified or contradicts itself**
- **No official source:** the draft stays in DRAFT, marked "Unverifiable". Nothing is published. The card keeps its current version and shows "Verification pending" in the admin view only.
- **Conflicting values on one page:** publish the conservative value, flagged "conflicting source". Contact the issuer and file their response as supporting evidence.

**W13: Support access (break-glass).**
1. The user generates a one-time consent code in Settings.
2. Support enters the code and a ticket number.
3. Support gets read-only access for 2 hours. The user is notified, and the session is audited.

### 13.4 Admin states and errors

| Situation | What the admin sees |
|---|---|
| Overlapping validity on publish | "Overlaps v4 (from 1 Jan 2026, open-ended). Close v4 on 15 May 2026?" [Close and publish] |
| Missing citations | List of rows without citations, each linking to the editor |
| Reference scenario mismatch | Expected vs new values. The reviewer must acknowledge each change |
| Quote not found | Red: "This text isn't in the document. Check the page, or re-select the text" |
| Extraction refused or failed | "AI drafting unavailable for this document. Continue manually." |
| Concurrent edit | "Kabir edited this draft 2 minutes ago. Reload to see changes." |
| Session without MFA | Blocked at sign-in |

---

## 14. Empty, Loading, Success and Error States

### 14.1 Global patterns

| State | Pattern | Rules |
|---|---|---|
| **Loading** | Skeletons shaped like the final content. Buttons show a spinner and stay disabled | Over 3 s: "Still working…". Over 10 s: message + Retry. Never a blank screen |
| **Empty** | Illustration-free text: what this is, why it's empty, **one primary action** | Never "No data". Explain the next step |
| **Success** | A toast for small actions (3 s, dismissible). An inline confirmation for important ones (purchase saved, reward check) | Never a success state for something that didn't happen. Optimistic updates only for toggles, which revert on failure |
| **Validation error** | Inline under the field, plus focus on the first error | Plain language. Says how to fix it |
| **System error** | Inline in the affected section, with "Retry" and a short reference ID | Other sections stay usable. User input is preserved |
| **Offline** | Top banner "You're offline". Writes disabled | Read-only cached views where possible |
| **Session expired** | Silent refresh, else sign-in with a return URL | Unsaved form input is kept in session storage (except notes) |
| **Rate limited** | "You've done this a lot in a short time. Try again in {n} minutes." | Anonymous users: "Sign in to continue" |
| **Partial result** | Ranked cards plus "Not ranked" entries with reasons | Never hide a selected card |
| **Stale data** | An amber badge with the date ("Rules verified 97 days ago") | Confidence is lowered automatically |
| **Maintenance** | A full-page notice with the expected time | Admin panel too |

### 14.2 Per-feature state matrix

| Feature | Loading | Empty | Success | Error |
|---|---|---|---|---|
| 1 Card selection | Search results skeleton | "Add the credit cards you already hold" | "Added · rules verified {date}" | Search/add failed → retry. Unsupported → Request |
| 2 Optimizer | "Checking 3 cards against verified rules…" | No cards → Add cards / Compare popular cards | Results + "Updated with your answer" | Calculation failed → inputs kept + Retry. Card unavailable → Not ranked |
| 3 Valuation | Sheet skeleton | No method → "Points valued at ₹0" | "Points now valued for travel bookings" | Save failed → old method kept |
| 4 Reward check | "Checking your rewards…" | "Record a purchase after you buy…" | Verdict shown | Re-check failed → previous verdict kept |
| 5 Why this card | Panel skeleton | n/a | n/a | "Couldn't load the details" + Retry (L2 numbers stay) |
| 6 Recording | Saving spinner | No cards → "Add the card you used first" | "Saved. Expected rewards …" | "Not saved yet. Retry" (safe) |
| 7 Portfolio | Section skeletons | "Not enough information yet" | n/a | Retry |
| 8 Advisor | Card skeleton | "We'll review your card fit after a few purchases…" | "Saved" / "Dismissed" | Retry |
| 9 Card info | Skeleton | "Rules not yet verified" | "Thanks, our team will check" (report) | 404 → catalogue |
| 10 Receipt | Stepper (Uploading → Checking → Reading) | "We couldn't read the details. Please enter them." | Purchase saved | Type/size/not-a-receipt/unreadable/timeout |

### 14.3 Error copy for API problem codes

| API code | User message | Action |
|---|---|---|
| `VALIDATION_FAILED` | Field-specific text | Fix the field |
| `SENSITIVE_DATA_DETECTED` | "Please don't enter card numbers. We never need them." | Edit the text |
| `RULES_UNAVAILABLE_FOR_DATE` | "No verified rules for this card on {date}." | Change date / continue without this card |
| `NOT_FOUND` | "We couldn't find that. It may have been deleted." | Go back |
| `IDEMPOTENCY_KEY_REUSED` | (silent: show the existing result) | n/a |
| `CONSENT_REQUIRED` | "Turn on {purpose} to use this." | Settings |
| `RATE_LIMITED` | "Try again in {n} minutes." | Wait / sign in |
| `UNAUTHENTICATED` | (silent refresh or sign-in) | n/a |
| `INTERNAL` / `UNAVAILABLE` | "Something went wrong on our side. Your information is safe. Reference {id}." | Retry |

---

## 15. Edge Cases and Alternative Paths

| # | Case | What the user sees | Next available action | Behind the scenes | Phase |
|---|---|---|---|---|---|
| 1 | **No cards added** | Compare disabled: "Add the cards you hold to compare them" | Add cards · Compare popular cards | Catalogue picker (anonymous-style) | MVP |
| 2 | **Unsupported card** | "We don't have verified rules for this card yet" | Request this card · compare without it | Feedback row. Notify when supported (with consent) | MVP |
| 3 | **Wrong card variant selected** | Card details → Change variant. With purchases: "Apply to past purchases?" | Yes (recalculate) / No (keep history, add as new card) | New expected rewards. Old ones kept. Checks re-run | MVP/P2 |
| 4 | **No eligible card** (all excluded, e.g. wallet top-up) | "None of your cards earn rewards on this." Default tab: Best immediate price | Pick the card without fees | Results still computed. Exclusion reasons in Why | MVP |
| 5 | **Merchant offer has expired** | Not applied. A user-entered offer shows "ended on {date}" | Edit or remove the offer | Validity checked against the purchase date (IST) | MVP |
| 6 | **Product URL can't be parsed** | "We couldn't recognise this shop" (or "Short links can't be checked") | Choose the shop / paste the full link | The link is discarded. Only the domain is ever used | MVP |
| 7 | **Purchase price unavailable** | Price field required: "Enter the price you see at checkout" | Enter price | We never fetch prices in the MVP | MVP |
| 8 | **Reward conditions uncertain** | Confidence Low + range + "Depends on how the shop's bank classifies the payment" | Read Why. Proceed | Three-valued logic. Expected case resolves against the user | MVP |
| 9 | **Cards almost identical** | "Practically equal: difference ₹42". No winner highlight | Choose by convenience | Materiality threshold max(₹100, 0.1%) | MVP |
| 10 | **User changes the purchase amount** | Edit purchase → results recalculated. "Updated from ₹1,50,000" | Compare | New linked comparison. Old one kept in history | MVP |
| 11 | **Paid with a different card than recommended** | S16: "Expected rewards calculated for SimplyCLICK, the card you used" | View purchase | Prediction uses the card actually used | P2 |
| 12 | **Wrong transaction amount entered** | Edit purchase → "Expected rewards updated (was 400, now 375)" | Save | New prediction row. Reward check re-runs if actual rewards exist | P2 |
| 13 | **Rewards not yet credited** | "Awaiting rewards · expected by 15 Jan". After that date: "Rewards due: did they arrive?" | Enter rewards / wait | Reminder 2 days after the expected date (if consented) | P2 |
| 14 | **Actual lower than predicted** | Reward check with cause, question or investigation | Answer · copy bank query | Hypotheses (cap, exclusion, rounding, version boundary, EMI, refund, variant) | P2 |
| 15 | **User submits incorrect reward info** | Reward check → Edit / Remove entry | Correct it | The check re-runs. History shows the replaced verdict | P2 |
| 16 | **Purchase refunded** | Record refund → full: "Refunded: no rewards expected (points may be reversed)". Partial: expected reduced | Save | Refund method from the card's rules. Alternative methods tested | P2 |
| 17 | **Merchant transaction reversed** | Same as refund, type "Reversal". Negative points entry allowed: "Points were reversed" | Save | Clawback hypotheses (e.g. EMI conversion) | P2 |
| 18 | **Official card rules changed** | Home notice: "Regalia Gold rules changed on 15 May". Comparisons after that date use the new rules. A purchase between recommendation and rule change shows "Rules changed between your comparison and purchase" | What changed (version history) | Valid-time lookup by purchase date | MVP/P2 |
| 19 | **Rules corrected by our team** | Affected purchase: "We corrected this card's rules on {date}. Expected rewards updated (original kept)" | View both | Supersede workflow. Predictions never overwritten | P2 |
| 20 | **Source document can't be verified** (admin) | Admin: draft stays "Unverifiable". Users: no change (current version remains) | Contact issuer / wait | Nothing unverified is ever published | Admin |
| 21 | **OCR can't read the receipt** | "We couldn't read this receipt clearly" + any fields found | Enter manually (prefilled) / retake | Image deleted. Nothing saved without confirmation | P4 |
| 22 | **No suitable new card found** | "You're well covered. The best option would add only ₹620 a year after fees" | None needed | NO_CHANGE verdict is a normal, positive outcome | P3 |
| 23 | **Card recommendation data incomplete** | "We couldn't evaluate some cards right now (rules being updated)" or "Not enough information yet" | Add spending profile | Stale or incomplete candidates excluded | P3 |
| 24 | Card rules stale (> 90 days) | Amber badge "verified 97 days ago". Confidence max Medium | Proceed | Freshness SLA | MVP |
| 25 | Card retired by issuer | "We no longer maintain rules for this card" | Keep (Low confidence) / remove | Historical purchases still verifiable with old versions | MVP |
| 26 | Prime unknown and user taps "Not sure" | The banner collapses to a one-line reminder. Results stay conservative | Answer later | Expected case = non-Prime | MVP |
| 27 | Cap usage unknown | Assumption: "Assumes you haven't used this month's 5X cap. [I have, about ___]" | Enter usage | Worst case shows zero headroom | MVP |
| 28 | Future-dated comparison crosses an announced rule change | "Rules change on 1 Jan. Results use the rules for your chosen date" | Change date | Future valid-from versions | MVP |
| 29 | Duplicate purchase | "Looks like you already recorded this" | View existing / save anyway | Heuristic match on card + merchant + amount + date | P2 |
| 30 | Statement total doesn't match and not all purchases recorded | "Your statement includes purchases we don't know about, so we can't check individually" | Record missing purchases | Group reconciliation: insufficient information | P2 |
| 31 | More rewards than expected | "You received more than we predicted. Possibly a promotion we don't track" | None | Analyst signal | P2 |
| 32 | Anonymous user hits the rate limit | "Sign in to keep comparing" | Sign in | 20/hour/IP | MVP |
| 33 | Consent withdrawn for reminders | "Reminders will stop" | n/a | Jobs check consent at send time | P2 |
| 34 | Account deletion requested | Signed out. "Scheduled for deletion on {date}. Sign in within 7 days to cancel" | Cancel by signing in | Deletion job + retention store per counsel | MVP |
| 35 | User types a card number into a note | "Please don't enter card numbers. We never need them." | Edit | Luhn detection, server-side | MVP |
| 36 | EMI conversion after a full-payment purchase (e.g. Amazon Pay ICICI) | If the user records "Converted to EMI": "ICICI reverses rewards on EMI conversions. Expected rewards now 0" | Save | EMI clawback rule | P2 |
