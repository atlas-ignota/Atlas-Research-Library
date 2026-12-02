---
type: source
kind: dataset
title: "DSIT spending over £25,000 in 2025"
author: ["Department for Science, Innovation and Technology"]
issued: 2026-01-29
publisher: "GOV.UK"
link: "https://www.gov.uk/government/publications/dsit-spending-over-25000-in-2025"
accessed: 2026-10-19
license: "Open Government Licence v3.0"
tier: 2
areas: ["The field"]
topics: ["Focused research organizations: funding, outputs and transitions"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DSIT spending over £25,000 in 2025

**Provenance.** Original monthly DSIT transaction files, found through a spending-data search rather than the award announcement. All twelve 2025 files downloaded and searched in delegated work; root checked the March, August, September and November headers and matching raw rows, and December's header problem. Files are in the run's downloads folder, named in logs/codex-2.md; direct official CSV links below preserve the cited editions. Publication date comes from the parent GOV.UK page, not the dates of payments. No partial extract is represented as a full text of the annual dataset.

**Who is behind it.** The paying department publishes its own transparency ledger. Stronger evidence of reported payment than a press announcement; not the recipient's bank reconciliation, the signed award contract or a complete statement of every payment and funding condition.

## Facts
- March's schema explicitly labels columns "Date of Payment", "Supplier", "Transaction Number" and "Amount". The Bind row names "Bind Research", transaction "663888", amount "12463125" ([March CSV](https://assets.publishing.service.gov.uk/media/69735d20d8adeaf26604059b/dsit-spending-over-25000-march-2025.csv), data row 191 / physical line 192). Original DSIT record, published in the 2026 release: £12,463,125 reported paid, not £12.9m inferred from an announcement. Header/row alignment checked in raw CSV and HTML preview. ^f1
- The same row's Date of Payment is "12/03/2025" and its description is "Dsit - Research Ventures Catalyst-r & D Research And Development Expenditure" (March CSV, transaction 663888). Original payment date and programme assignment; Supplier Type says Grant, which does not resolve the endowment's detailed legal terms. ^f2
- The August RVC row identifies "ASTON UNIVERSITY", transaction "709422", date "04/08/2025" and amount "190188.00" ([August CSV](https://assets.publishing.service.gov.uk/media/6a6a190604a15c6ca8ba47b6/dsit-spending-over-25000-aug-2025.csv)). November identifies "Aston University", transaction "733413", date "04/11/2025" and amount "£301,254.00" ([November CSV](https://assets.publishing.service.gov.uk/media/6aa3ff8bc5796a7a179c672a/dsit-spending-over-25000-nov-2025.csv)). Original reported university payments, header/row alignment checked; neither row names MEMetic. ^f3
- The September RVC row identifies "KINGS COLLEGE LONDON", transaction "719317", date "10/09/2025" and amount "468486.00" ([September CSV](https://assets.publishing.service.gov.uk/media/6a6a1922d500fc17835859ab/dsit-spending-over-25000-sept-2025.csv)). Original reported university payment, header/row alignment checked; the row does not name PharosAI. ^f4
- A December row contains "Kings College London", "750656", "19/12/2025" and "£1,621,581.00" with RVC in the description ([December CSV](https://assets.publishing.service.gov.uk/media/6aa3ffa762ec7fe7bedf5448/dsit-spending-over-25000-dec-2025.csv)). **Alignment caveat:** this file has no actual header and its preview incorrectly promotes the first transaction into a header. Meanings are inferred from the matching ten-column November layout, not independently confirmed by a December schema. ^f5

## Views
No programme-effectiveness assessment is made in the transaction data. ^v1

## Summary
The most direct public cash-flow evidence found is the March transaction reporting £12,463,125 paid to Bind on 12 March 2025 under RVC. It should be kept separate from the £12.9m announced DSIT award, the matching non-public component and Bind's later deferred-income balance. The ledger does not explain the difference between the announced amount and the identified payment, so no explanation or implied payment schedule is supplied here.

The later files also contain RVC payments to Aston and King’s College London. Their programme descriptions are explicit, but the rows identify institutions rather than individual ventures. They are retained as payment-record evidence without treating them as verified venture receipts or total grant drawdowns. December has an additional schema defect that prevents an unqualified claim about its date/amount column labels.

The delegated search identified five RVC-related rows across the twelve monthly files. This is a search result within this particular release, not a universal all-time payment total. Departmental publication thresholds, period coverage, possible amendments and university-level recipient naming all constrain reconciliation with award announcements.

## Key numbers
- £12,463,125: named Bind payment, f1–f2; distinct from £12.9m announced award.
- £190,188 and £301,254: named Aston RVC rows, f3; £468,486: named King’s RVC row, f4.
- £1,621,581: December King’s row with explicit schema caveat, f5.

## Methods and limits
Raw CSV inspection and header/row checks, not a PDF-table extraction. November/December use a legacy encoding for pound signs; read as Windows code-page text rather than accepting replacement characters from UTF-8 decoding. Do not infer milestone attainment from payment, cash paid from an unrelated grants-register accrual, or complete award value from the sum of identified rows. [[Bind Research - First accounts and government funding receipts]] supplies the recipient's separately reported receipt evidence.

## 2026-10-19 — codex-1 — gpt-6

**Provenance.** Same annual dataset, extended to external AI-evaluation supplier payments. Delegated worker searched all twelve monthly previews for Pattern and Rethink. Root checked the March, April and July original preview headers and aligned Pattern rows; no second note created for the dataset. Parent page was first published January 29, 2026 and last updated July 30, 2026.

### Facts

- March's AISI consultancy row gives supplier "Pattern Labs Tech Inc", transaction "670066", Amount "260100", Date of Payment "30/03/2025" ([March original preview](https://www.gov.uk/csv-preview/69735d20d8adeaf26604059b/dsit-spending-over-25000-march-2025.csv)). Original government report of £260,100 paid; headers and cells checked together. ^f20261019-1
- April's corresponding supplier row gives transaction "668259", Amount "153000", Date of Payment "04/04/2025" ([April original preview](https://www.gov.uk/csv-preview/69735d123f2908a34904059e/dsit-spending-over-25000-april-2025.csv)). Original government report of £153,000 paid; headers and cells checked. ^f20261019-2
- July gives transaction "695833", Amount "45900.00", Date of Payment "31/07/2025" for the same supplier ([July original preview](https://www.gov.uk/csv-preview/6a6a18c204a15c6ca8ba47b5/dsit-spending-over-25000-july-2025.csv)). Original government report of £45,900 paid under AISI Consultancy Expenditure; column alignment checked despite July's two extra leading columns. ^f20261019-3

### Summary and limits

The three identified payments sum to £459,000 (own arithmetic: £260,100 + £153,000 + £45,900). They are reported cash transactions, not award ceilings or the supplier's annual recognised revenue. The records give an AISI/Digital Tech NRF consultancy description, without a contract identifier linking them to a particular evaluation award. The matching £459,000 headline of [[Pattern Labs accessible cyber attacks evaluation award 2024]] does not establish that connection. Do not add payment totals to award values as separate market sales. VAT treatment is not specified in these rows.

The delegated exact-string search found no Rethink match; that is not evidence of zero payments. Thresholds, naming, periods and fiscal sponsorship constrain completeness. [[Irregular frontier AI security - 2025 financing and confidential inference]] supplies the company's Pattern Labs identity history and a separate revenue claim.

