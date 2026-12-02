---
type: "source"
kind: "dataset"
title: "US Civil Aviation Accident Statistics, 2005–2024: Table 5, US Air Carriers Operating Under 14 CFR 121"
author: ["National Transportation Safety Board"]
publisher: "National Transportation Safety Board"
link: "https://www.ntsb.gov/safety/Documents/AviationAccidentStatistics_2005-2024_20260112.xlsx"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Validation of quantitative risk assessments"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# US Civil Aviation Accident Statistics, 2005–2024: Table 5, US Air Carriers Operating Under 14 CFR 121

## Provenance
Read Table 5 of NTSB's primary workbook and its [statistical-review glossary](https://www.ntsb.gov/safety/Pages/research.aspx). Table coordinates/headers verified directly in spreadsheet XML, not flattened PDF text. Workbook filename suggests January 12,2026; page updated April 21,2026. No asserted issue date beyond those edition observations.

## Who is behind it
NTSB accident counts combined with FAA activity/exposure data. Primary federal statistics; coverage is US Part 121 scheduled/nonscheduled carriers, not the world fleet or just design-related failures.

## Facts
- Table 5 covers 2005–2024 US Part 121 service. The "Fatal" accident columnD and "Flight Hours" columnG, rows 6–25, sum to 17 fatal accidents/362,535,610 hours; "Departures" columnI sums 187,608,748. Original counts/exposure, summed here:4.689×10^-8 fatal accidents/hour or 9.061×10^-8/departure. ^f1
- In 2024 Table 5 row 25 reports zero fatal accidents over 19,878,434 hours and 9,274,699 departures (headers "Fatal", "Flight Hours", "Departures"). A zero count for one year does not establish a zero underlying rate. Original statistics as of this edition. ^f2
- NTSB says intentional acts are "excluded from accident rate computations" (glossary). Counts can include them. These aggregated count/exposure ratios are this note's raw calculations, not NTSB's separately adjusted published rate series. ^f3

## Views
No numerical claim that these data validate a particular certified system probability is supplied by NTSB.

## Summary
The workbook provides actual exposure for aviation context. Its all-cause fatal-accident count includes fatalities on the ground: the 2022 row reports one fatal accident and zero fatalities aboard. Thus even fatal accidents are not the same endpoint as FAA's catastrophic-system-condition category. Hour- and departure-based rates must also remain distinct. This dataset can contextualize safety performance, but cannot by itself test a per-condition 10^-9/hour allocation.

## Key numbers
- 17/362,535,610 hours ≈4.689×10^-8/hour;17/187,608,748 departures ≈9.061×10^-8/departure;2005–2024, Table 5.

## Methods and limits
Sheet title/headers and row coordinates checked; exposure sums independently recalculated. No causal breakdown into system design, crew, environment or maintenance. Raw-count rates may differ from adjusted official rates; neither should be silently equated with an individual system's certification criterion.
