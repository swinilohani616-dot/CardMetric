# Appendix: Sources and Verification Register

All items were checked against the listed sources in a research pass on **1 December 2026** (the document's reference date). "Verified" means the statement matches the source as read on that date. It does **not** mean the source can't change. Re-verify anything you rely on before launch, and treat this register as a starting point for counsel, not legal advice. Dates marked *computed* are arithmetic from a stated period (e.g. "eighteen months after publication"), not published dates.

---

## A. Regulatory sources

| Topic | Source | Key points used in this architecture |
|---|---|---|
| DPDP Rules 2025 | G.S.R. 846(E), Gazette 13 Nov 2025: https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf (PIB release 2190014, 14 Nov 2025) | Commencement: Rules 1, 2, 17–21 on publication. Rule 4 after 1 year (~13 Nov 2026, *computed*). Rules 3, 5–16, 22, 23 after 18 months (~13 May 2027, *computed*). R3 notice contents. R6 safeguards incl. 1-year log retention. R7 breach notice (users without delay; Board without delay + report within 72 h). R8 erasure/retention incl. R8(3) 1-year minimum retention of personal data, traffic data and logs. R9 contact details. R10 children. R14 grievances ≤ 90 days. R15 cross-border |
| DPDP Act 2023 | https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf | s.6 consent/withdrawal. s.9 children. s.16 cross-border (negative-list model). Schedule penalties (up to ₹250 crore for security-safeguard failures). Act commencement split (G.S.R. 843(E)) seen **only in secondary sources** |
| CERT-In Directions | No. 20(3)/2022-CERT-In, 28 Apr 2022: https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf. FAQ: https://www.cert-in.org.in/PDF/FAQs_on_CyberSecurityDirections_May2022.pdf | Applies to body corporates. 6-hour incident reporting. Point of contact. 180-day logs "within the Indian jurisdiction" (FAQ Q35/Q36 inconsistent). NTP sync |
| RBI card data storage | RBI (Digital Payments – Card-based transaction) Directions, 2026, 27 Nov 2026: https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=13760 | Section N: only issuers/networks store card data for card-not-present payments. Others may store last four digits + issuer name for tracking/reconciliation. Network-choice provisions carried over from the 6 Mar 2024 circular |
| RBI credit card conduct | RBI (Commercial Banks – Credit Cards and Debit Cards: Issuance and Conduct) Directions, 2025, 28 Nov 2025 (updated 1 Oct 2026): https://www.rbi.org.in/scripts/BS_ViewMasDirections.aspx?id=13155 | ¶72 reward transparency on issuer websites. ¶11 KFS/MITC. ¶41, ¶44 DSA/DMA conduct and issuer liability |
| RBI Account Aggregator | RBI (NBFC – Account Aggregator) Directions, 2025: https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=12936. Sahamati FI types: https://sahamati.org.in/data-fi-types-available-on-aa/. Sahamati FAQ: https://sahamati.org.in/faq/ | FIUs must be regulated by a financial-sector regulator. Unregulated firms only as technology providers. No credit-card FI type in Sahamati's list (last updated 15 Dec 2024) |
| RBI payment data storage | RBI/2017-18/153, 6 Apr 2018: https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=11244 | Applies to payment system operators and banks |
| NPCI RuPay credit card on UPI | RuPay Consolidated Circular NPCI/RuPay/CC/01, 18 Sep 2026: https://www.npci.org.in/uploads/Ru_Pay_Consolidated_Circular_V1_0_b9a1bd52b3.pdf | §8.11: rewards via UPI not lower than on RuPay credit card transactions (exception where no interchange) |
| CCPA dark patterns | Guidelines for Prevention and Regulation of Dark Patterns, 2023: https://ccpa.doca.gov.in/files/The%20Guidelines%20for%20Prevention%20and%20Regulation%20of%20Dark%20Patterns,%202023_1732707717.pdf | Interface interference, false urgency, bait and switch, disguised ads |
| CCPA misleading ads | Guidelines for Prevention of Misleading Advertisements, 2022 (F.No. J-25/4/2020-CCPA(Reg)) | ¶12 claims must be substantiated, with the source and date. ¶11 disclaimers. ¶14 material connections |
| E-Commerce amendment | Consumer Protection (E-Commerce) (Amendment) Rules, 2026, in force 1 Jan 2027 (PIB release 2308759, 10 Sep 2026; gazette text not read) | Dark-pattern compliance, annual self-audit, sponsored-listing disclosure. Applicability to us: legal review |
| TRAI DLT | TCCCPR 2018 and amendments, latest 4 Nov 2026: https://www.trai.gov.in/sites/default/files/2026-11/Regulation_TCCCPR_04112026.pdf. PIB release 2046872 (20 Aug 2024) | Sender/template registration. URL/APK/callback whitelisting |

## B. Integrations, vendors and tools

| Topic | Source | Key points |
|---|---|---|
| Gmail scopes | https://developers.google.com/workspace/gmail/api/auth/scopes | `gmail.readonly`, `gmail.metadata`, `gmail.modify` are Restricted |
| Restricted-scope verification / CASA | https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification. https://support.google.com/cloud/answer/13465431. FAQ https://support.google.com/cloud/answer/13463817 | Security assessment by an authorised assessor, at least every 12 months. The developer pays the assessor |
| Permitted Gmail app types | https://developers.google.com/workspace/workspace-api-user-data-developer-policy | Reporting/monitoring examples are travel and package tracking. Expense tracking is not named in the current text |
| Limited Use | https://developers.google.com/terms/api-services-user-data-policy | Only user-facing features. No ads. Data not to be used for credit-worthiness or lending |
| Sign-in scopes | https://support.google.com/cloud/answer/13463073 | Sign-in scopes are non-sensitive (partially verified: `openid`/`email`/`profile` aren't named explicitly) |
| Google Play SMS policy | https://support.google.com/googleplay/android-developer/answer/10208820 | READ_SMS for default handlers. Exceptions include "SMS-based money management" via declaration |
| Amazon PA-API / Creators API | https://affiliate-program.amazon.com/creatorsapi/docs/en-us/paapiv5-deprecation. https://affiliate-program.amazon.com/creatorsapi/docs/ | PA-API 5 deprecated. Creators API needs 10 qualifying sales in 30 days. No bank/card offer fields |
| Amazon.in Conditions of Use | https://www.amazon.in/gp/help/customer/display.html?nodeId=200545940 (last updated 16 Jun 2026) | Excludes data mining, robots and extraction tools, and the collection of listings and prices |
| Flipkart Affiliate | https://affiliate.flipkart.com | API docs dated. Onboarding status not verified |
| HDFC developer portal | https://developer.hdfc.bank.in/api-catalog | Partner-only APIs after approval. No public reward-rule/offer API |
| Vercel regions and Hobby terms | https://vercel.com/docs/regions. Vercel terms §4 | `bom1` (Mumbai) region. Hobby plan is personal/non-commercial only |
| Cloud regions | Google Cloud, AWS, DigitalOcean, Supabase, Neon, Render, Railway region documentation pages (accessed 1 Dec 2026) | Cloud Run + Cloud SQL in asia-south1/2. AWS RDS/ECS in ap-south-1/2 (App Runner closed to new customers). DO BLR1 App Platform, Managed PostgreSQL, Spaces. Supabase Mumbai. **No India region** for Neon, Render, Railway |
| Fly.io | https://docs.fly.io/reference/regions | `bom` absent from the current list (status unclear) |
| PostgreSQL 18 | https://www.postgresql.org/docs/18/functions-uuid.html | Released 25 Sep 2025. Native `uuidv7()` |
| Python libraries | PyPI release pages | procrastinate 3.12.0 (19 Nov 2026), import-linter 2.17 (18 Nov 2026), schemathesis 4.34.4 (27 Nov 2026): all actively maintained |
| MinIO | https://github.com/minio/minio | Repository archived, "no longer maintained". No maintained free community binary |
| Claude API | Anthropic SDK documentation (Section 16) | Structured outputs via `messages.parse`. Citations can't be combined with structured outputs. PDF limits 32 MB / 600 pages. Message Batches. Current model IDs |

## C. Card terms used in examples (official pages, retrieved 1 Dec 2026)

| Card | Official sources | Terms used (simplified) | Notes / conflicts found |
|---|---|---|---|
| HDFC Regalia Gold | hdfc.bank.in/credit-cards/regalia-gold-credit-card. Fees-and-charges page. Regalia-Gold-Product-feature-change.pdf. Regalia Gold reward points T&C PDF | 5 RP per ₹200 (from 15 May 2026), minimum ₹200. 5X at Myntra, Nykaa, Reliance Digital, Marks & Spencer, 5X portion capped at 5,000 RP/month. No RP on fuel, EasyEMI, wallet loads, rent, government. Redemption: flights/hotels ₹0.50 (≤ 70% of booking, 50,000 RP/month), products/vouchers up to ₹0.35, Exclusive Gold Catalogue ₹0.65, statement credit ₹0.20 **or** ₹0.15. Redemption fee ₹99 + taxes. Fee ₹2,500 + taxes, waived at ₹4 lakh spend | The same page lists two statement-credit values. The calculator still shows the old "4 RP" rate. SmartBuy caps not verified. The previous rate of 4 RP per ₹150 is **inferred** from the calculator |
| SBI Card SimplyCLICK | sbicard.com product data. SimplyClick-TnC.pdf | 1 RP per ₹100. 10X at listed partners (Apollo 24\|7, BookMyShow, Cleartrip, Domino's, GyFTR via a specific link, IGP, Myntra, Netmeds, Swiggy, Tata CLiQ from 20 Mar 2026, Yatra). **Amazon is not a 10X partner.** 5X other online, capped at 10,000 RP/calendar month. 4 RP = ₹1. Exclusions: wallet, fuel, rent, government, gaming. EMI/Flexipay points reversed. Expiry 24 months. Fee ₹499 + taxes, reversed at ₹1 lakh annual spend | What the 5X cap applies to is ambiguous (Section 13.10 E1). No 10X cap stated. Redemption fee not verified |
| Amazon Pay ICICI | icici.bank.in product page. tc-for-amazon-pay-credit-card.pdf ("last updated Oct 12, 2026") | 5% Prime / 3% non-Prime on Amazon.in. 2% on specified Amazon Pay categories. 1% elsewhere. No rewards on fuel, gold/precious metals, tax, any EMI (clawback on conversion), rent, and education/international/utility outside Amazon. Credited as Amazon Pay balance within 2 working days after the billing cycle. No joining/annual fee | Rounding to whole rupees is an assumption |

**These terms are examples to exercise the engine. Production values must come from rule versions published through the maker-checker workflow (Section 17).**

## D. Not verified (treat as open)

1. The primary text of the DPDP Act commencement notification (G.S.R. 843(E)), and therefore the exact end date of IT Act s.43A / SPDI Rules.
2. Whether any country is restricted under DPDP s.16/R15, or any Significant Data Fiduciary has been notified (only absence found, in secondary sources).
3. DPDP Removal of Difficulties Order 2026 and timeline proposals (secondary only).
4. A ReBIT `CREDIT_CARD` schema, and any bank live as a credit-card data provider.
5. Gazette text of the E-Commerce (Amendment) Rules 2026.
6. TRAI callback-number whitelisting status. The principal DLT registration clause text.
7. Whether NPCI's 2026 UPI MDR applies to RuPay credit cards on UPI.
8. Regulatory treatment of card comparison/referral apps (SEBI, DSA, LSP): **needs legal review**.
9. Google's explicit listing of `openid`/`email`/`profile` as non-sensitive. Assessor fees. Dated 2025–26 changes to CASA.
10. Official PA-API 5 shutdown date. Creators API support for amazon.in. Flipkart affiliate onboarding.
11. ICICI/Axis developer portal contents. Any SBI Card developer API.
12. Fly.io `bom` region removal. Supabase Auth/Storage region co-location. MinIO "AIStor Free" licence terms.
13. HDFC SmartBuy accelerated caps for Regalia Gold, and which statement-credit value is current.
14. Regional availability of Cloud KMS and Secret Manager in asia-south1 (confirm at setup).
