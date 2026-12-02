---
type: source
kind: report
title: "Final Report: Utility Distribution Audit of Consumers Energy, Part One"
author: ["The Liberty Consulting Group"]
issued: 2024-09-23
publisher: "Michigan Public Service Commission"
link: "https://www.michigan.gov/mpsc/-/media/Project/Websites/mpsc/regulatory/reports/3rdparty/Consumers-Energy-Part-One-Report.pdf"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Final Report: Utility Distribution Audit of Consumers Energy, Part One

**Provenance.** MPSC-hosted Liberty Consulting audit, read introductory scope, reliability findings and Chapter VII pp.80–84. The CELID chart on printed p.82 / physical PDF p.86 was rendered and checked visually; its numeric labels were missing from helper text. Found through Michigan CELID searches.

**Who is behind it.** Liberty is the external consultant producing a distribution audit for the MPSC. It combines utility information, infrastructure inspections and comparisons with other utilities. The customer-duration figures repeat Consumers' data rather than independently timestamping individual outages; the comparative assessments also depend on compatible utility definitions.

## Facts

- The 2023 CELID24 chart label is "303,872" (p.82, Consumers CELID Hours, orange 2023 bar). Audit repetition of Consumers Energy records through 2023, reported September 2024. ^f1
- The same chart's 2023 CELID48 label is "158,173" (p.82, green 2023 bar), also repeated on p.83; the p.82 prose instead says 158,175. This is an original internal reporting discrepancy in the audit, not a resolved count. ^f2
- The 2022 CELID24 and CELID48 bars are "120,481" and 24,287 (p.82, orange/green 2022 bars). Audit repetition of utility records; year and series alignment checked visually. ^f3
- The executive summary defines CELID8 as customers with "one or more outages longer than eight hours" in the past year (p.4). Audit's definition as of September 2024; the p.82 description of hours during a year is less precise, so annual cumulative duration should not be assumed. ^f4
- Liberty says Consumers reports "CELID 8, CELID 24, and CELID 48" to MPSC (p.83). Audit account of utility reporting, September 2024; the directly read Michigan rules and I&M form corroborate these required thresholds. ^f5

## Views

- Liberty judges Consumers' CEMI4 and CELID8 levels worse than usually acceptable and recommends more targeted reliability attention (executive summary p.4; Chapter VII observations p.84). Expert comparative assessment, without a standardized cross-utility causal estimate or confidence interval. ^v1

## Summary

The audit preserves a five-year utility series of long-interruption customer counts, providing scale beyond the smaller I&M example. The visually checked chart records 303,872 customers for CELID24 and 158,173 for CELID48 in 2023, compared with 120,481 and 24,287 in 2022. Those are annual threshold populations, not a count of independent storms or a sum of customer-hours.

Definition reading matters here. The executive summary describes at least one outage longer than eight hours, while the p.82 section discusses hours during a year without explicitly distinguishing single-event and annual-total duration. The executive summary and Michigan rule support a single-interruption interpretation. However, the audit alone does not reproduce a full calculation specification for all historical years. The note therefore records that interpretation and retains the scope uncertainty rather than silently treating the series as annual cumulative hours.

There is also a small but explicit numerical discrepancy. The 2023 green chart label and p.83 use 158,173, whereas p.82 prose uses 158,175. The checked chart value is preserved with the warning. The adjacent CEMI charts distinguish including versus excluding MEDs; the CELID chart has no equivalent explicit MED legend. The text attributes the 2023 long-duration experience to two catastrophic storms, which establishes storm inclusion but not a fully enumerated filter specification.

The source is valuable as a regulator-commissioned compilation and a lead to the underlying utility returns. It does not provide exact 72-/168-hour tails, public customer histories, or a transmission/generation failure allocation.

## Key numbers

| Reporting year | CELID8 | CELID24 | CELID48 |
|---|---:|---:|---:|
| 2019 | 449,268 | 186,105 | 66,514 |
| 2020 | 348,878 | 144,267 | 48,482 |
| 2021 | 566,302 | 287,506 | 115,835 |
| 2022 | 369,465 | 120,481 | 24,287 |
| 2023 | 496,961 | 303,872 | 158,173 |

Location: Consumers CELID Hours, printed p.82 / PDF p.86; all labels visually checked. The 2023 CELID48 prose discrepancy remains unresolved.

## Methods and limits

- Repeats utility customer records; field inspections in other chapters are not independent validation of every outage duration.
- Single-interruption interpretation follows explicit executive-summary language; historical algorithm and threshold equality conventions not reproduced.
- Storms are included; no separate explicitly labeled MED-excluded CELID chart.
- Distribution-system audit includes high-voltage distribution/subtransmission context; no clean upstream-cause duration decomposition.
- Ameren and ComEd comparisons in this audit are leads, not substitutes for reading their original filings.
