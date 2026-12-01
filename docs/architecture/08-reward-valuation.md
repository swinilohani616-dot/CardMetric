# Part 8: Reward Valuation Engine

Covers section 14. (Module M3.)

---

## 14. Reward Valuation Algorithm

### 14.1 The problem

A reward point is not money. Its value depends on what the user actually redeems it for, what that costs (fees, GST), how many points the redemption needs, whether the option is available, and whether the points expire first. Many cards publish ranges like "up to ₹0.35". The easiest way to mislead users is to quote the **maximum theoretical value**. The valuation engine exists to *avoid* that.

**Design principle:** the default value is what a typical user can **realistically** get without effort beyond the issuer's own redemption flow. Higher values are shown as clearly labelled alternatives ("up to …"), and they are used only when the user explicitly chooses a profile that includes them.

### 14.2 Data model

| Table | Owner | What it holds | Fact or opinion |
|---|---|---|---|
| `redemption_options` (per `card_rule_version`) | Knowledge base | Channel, ₹/point or transfer ratio, minimum points, max share of booking, redemption fee + GST flag, monthly caps (in `restrictions` and a `monthly_cap_points` column), availability, "up to" flag (`is_upper_bound`), citation | **Bank fact**, versioned |
| `unit_value_estimates` | Valuation team (analyst) | ₹ per airline mile / hotel point: `conservative` and `typical`, methodology, review date | **Our opinion**, always labelled "estimate" |
| `user_valuation_preferences` | User | Profile per program, preferred option, custom ₹/point | User choice |
| `tax_rates` | Knowledge base | GST rate on fees, by date | Fact |

Two additions to `redemption_options` beyond Section 9: `is_upper_bound BOOLEAN` (the source says "up to") and `monthly_cap_points reward_qty NULL`. Availability `LIMITED` is used when the catalogue is narrow, items are frequently out of stock, or the value applies only to selected items.

### 14.3 Valuation profiles

| Profile | Channels considered | Selection | Intended user |
|---|---|---|---|
| **CONSERVATIVE** | STATEMENT_CREDIT, AUTO_CASHBACK, MERCHANT_BALANCE | The statement-credit / cashback channel if one exists, else the *lowest* AVAILABLE option | "I just want money back" |
| **PRACTICAL** (default) | Conservative channels + PRODUCT_CATALOGUE, VOUCHER | *Highest* net value among **AVAILABLE** options (LIMITED excluded) | Most users |
| **TRAVEL** | Practical + TRAVEL_PORTAL + AIRLINE/HOTEL_TRANSFER | Highest net value. Transfers use the **conservative** unit estimate | Users who book travel with points |
| **CUSTOM** | One option the user picks, or a custom ₹/point | User's choice. A custom value is clamped to the highest documented value | Power users |

### 14.4 Algorithm

```python
REFERENCE_BATCH_POINTS = Decimal(5000)      # typical redemption size used to spread per-request fees [Assumption, configurable]

def value_points(points: Decimal, options: Sequence[RedemptionOption], profile: Profile,
                 prefs: Prefs, est: UnitEstimates, gst: Decimal, t: TraceBuilder) -> Valuation:
    if points <= 0:
        return Valuation.zero()
    usable = [o for o in options if o.availability != "SUSPENDED" and o.channel in profile.channels]
    if profile.excludes_limited:
        usable = [o for o in usable if o.availability == "AVAILABLE"]
    if not usable:
        return Valuation.zero(warning="NO_REDEMPTION_OPTION")

    rated = []
    for o in usable:
        gross = (o.inr_per_point if o.target_unit == "INR"
                 else (Decimal(1) / o.points_per_target_unit) * est.value(o.unit_value_estimate_key, profile.estimate_level))
        fee = (o.redemption_fee or 0) * (1 + (gst if o.fee_gst_applicable else 0))
        batch = max(o.min_points or 0, REFERENCE_BATCH_POINTS)
        net = gross - fee / batch                                   # fee drag spread over a typical redemption
        rated.append(Rated(o, gross, fee / batch, net))

    chosen = profile.choose(rated, prefs)                           # min for CONSERVATIVE, max otherwise, or the user's pick
    value = waterfall(points, chosen, rated, profile)               # respects monthly caps / max share of booking
    warnings = []
    if chosen.option.is_upper_bound: warnings.append("UPPER_BOUND_VALUE")       # "up to"
    if chosen.option.min_points and points < chosen.option.min_points:
        warnings.append("BELOW_MIN_REDEMPTION")                     # value assumes the balance reaches the minimum
    if chosen.option.channel == "MERCHANT_BALANCE": warnings.append("RESTRICTED_USE")
    if conflicting_sources(chosen.option): warnings.append("CONFLICTING_SOURCE_VALUES")
    t.valuation(profile, chosen, value, alternatives=sorted(rated, key=lambda r: -r.net), warnings=warnings)
    return Valuation(inr=q2(value), per_point=chosen.net, option=chosen.option.option_key,
                     range=(min(r.net for r in rated) * points, max(r.net for r in rated) * points),
                     warnings=warnings)

def waterfall(points, chosen, rated, profile) -> Decimal:
    """Fill the chosen option up to its monthly cap; the remainder goes to the next-best option of the same profile."""
    remaining, value = points, Decimal(0)
    for r in [chosen] + sorted([x for x in rated if x is not chosen], key=lambda x: -x.net):
        take = remaining if r.option.monthly_cap_points is None else min(remaining, r.option.monthly_cap_points)
        value += take * r.net; remaining -= take
        if remaining == 0: break
    return value                                                    # remaining > 0 => valued at 0 with warning
```

**Why the value is applied per point of *this* purchase:** the points are a marginal addition to the user's balance. The marginal value is the net ₹/point of the channel the user will eventually use. Fixed costs (the per-request fee) are spread over a reference batch, not over this purchase alone. Otherwise a small purchase would look worthless, and a large one would get the fee benefit twice.

**Expiry and breakage.**
- If `points_expiry_months` is set (SimplyCLICK points expire after 24 months, per its terms), the trace includes the expiry.
- If the user has given a balance and the projected balance at expiry is below `min_points`, the warning becomes `LIKELY_TO_EXPIRE` and **this purchase's points are valued at ₹0 in WORST mode**.
- Without balance data, the MVP warns but does not discount. A history-based breakage haircut is a Phase 4 option.

### 14.5 Worked example: 3,625 Regalia Gold points (from Section 13)

Redemption values from HDFC's official page (retrieved 1 December 2026). Fee: ₹99 + 18% GST = ₹116.82 per request → fee drag 116.82 / 5,000 = ₹0.023364 per point.

| Option (official) | Availability (analyst) | Gross ₹/RP | Net ₹/RP | Value of 3,625 RP | Used by |
|---|---|---|---|---|---|
| Statement credit | AVAILABLE. **The page states both ₹0.20 and ₹0.15**: `CONFLICTING_SOURCE_VALUES`, so the lower value is used until resolved | 0.15 | 0.126636 | **₹459.06** | CONSERVATIVE |
| Products / vouchers | AVAILABLE, `is_upper_bound` ("up to") | 0.35 | 0.326636 | **₹1,184.06** | PRACTICAL (default) |
| Flights / hotels (portal), max 70% of booking, 50,000 RP/month | AVAILABLE | 0.50 | 0.476636 | **₹1,727.81** | TRAVEL |
| Exclusive Gold Catalogue | LIMITED (narrow catalogue) | 0.65 | 0.626636 | ₹2,271.56 | Shown only as "up to" |

What the user sees: **"3,625 points ≈ ₹1,184** (vouchers, after the redemption fee). Range: ₹459 as statement credit, up to ₹2,272 via the limited Gold Catalogue. [Change how I redeem]"

**Other programs in the example**
- **SimplyCLICK:** 4 RP = ₹1 (official) → ₹0.25. The redemption fee was not verified in our research pass, so it is recorded as an **unmodelled term** ("SBI Card may charge a redemption fee, which is not included"). The value is shown with that disclosure and confidence capped at MEDIUM.
- **Amazon Pay ICICI:** credited as Amazon Pay balance. Valued at **₹1.00 face value** (it is spendable 1:1 on Amazon), flagged `RESTRICTED_USE`. We do not apply an arbitrary haircut. Users who rarely shop on Amazon can set CUSTOM (for example ₹0.80), and the explanation shows their number.

**Transfer ratios (illustrative, to show the mechanics):** suppose a program offered transfer partner X at 2 RP : 1 mile, and partner Y at 1 RP : 1 mile with a ₹199 transfer fee. Our internal conservative estimate is ₹0.60/mile for X and ₹0.30/point for Y's hotel points.

| Partner | Gross ₹/RP | Fee drag | Net ₹/RP |
|---|---|---|---|
| X | (1/2) × 0.60 = 0.30 | 0 | 0.30 |
| Y | 1 × 0.30 = 0.30 | 234.82 / 5,000 = 0.046964 | 0.253036 |

The TRAVEL profile picks X here unless the portal option is better. **Transfer estimates are never shown as bank facts.** They link to the methodology text and the review date.

**Waterfall with a monthly cap** (Travel profile, for portfolio/advisor annualisation): say a user expects to redeem 80,000 RP in one month. With the 50,000 RP/month portal cap: 50,000 × 0.476636 = 23,831.80, plus 30,000 × 0.326636 (next best: vouchers) = 9,799.08, for a total of ₹33,630.88. The naive 80,000 × 0.50 would be ₹40,000, an overstatement of ₹6,369.

### 14.6 How the engine avoids exaggerating savings

1. **Default = PRACTICAL**, never the maximum. The maximum appears only as a labelled "up to".
2. **"Up to" values are flagged.** LIMITED options are excluded from the default.
3. **Fees, GST and minimum redemption thresholds** are always applied.
4. **Conflicting source values use the lower value** and create an analyst task until the conflict is resolved.
5. **Transfer and partner valuations are our estimates.** They are labelled as such, the conservative estimate is used, and the methodology is published.
6. **Constraints are respected**: max share of booking, monthly redemption caps (waterfall).
7. **Restricted-use currencies** (merchant balance) are flagged.
8. **Values are never added up across mutually exclusive redemptions.**
9. **Expiry and threshold warnings** are shown, and in WORST mode they can reduce the value to zero.
10. **Every valuation has a trace step**: the option chosen, gross and net rates, fee drag, alternatives, and the citation.
11. **Copy guidelines:** say "worth about ₹1,184", never "you save ₹1,184". Savings language is reserved for differences between options, computed on the same basis. Consumer-protection guidance on misleading claims applies (see Section 18 and [appendix-sources.md](appendix-sources.md)). [Legal review]

### 14.7 Unavailable options

| Situation | Behaviour |
|---|---|
| Issuer suspends a redemption channel | The analyst publishes a new rule version with `availability = SUSPENDED` (fast-track maker-checker). The engine skips it from that version's `valid_from` |
| All channels in the profile are unavailable | Fall back to the next lower profile with warning `PROFILE_FALLBACK`. If none are available → value 0 with `NO_REDEMPTION_OPTION`, and confidence LOW |
| The user's CUSTOM option is now suspended | Fall back to PRACTICAL and notify the user |
| Unit estimate older than 180 days | Warning `STALE_ESTIMATE`. Transfer options are excluded from TRAVEL until it is re-reviewed |

### 14.8 Interfaces

- Engine: `value_points(points, options, profile, prefs, estimates, gst, trace) -> Valuation` (pure).
- API: `GET /api/v1/catalog/cards/{slug}/redemption-options` (public), `GET/PUT /api/v1/me/valuation-preferences` (user).
- Tests: Section 20.4 (valuation scenarios V1–V9).
