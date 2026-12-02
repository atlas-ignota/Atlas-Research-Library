---
type: "source"
kind: "report"
title: "Taulbee Survey 2025: Annual Report — Faculty Salaries"
author: ["Computing Research Association"]
publisher: "Computing Research Association"
link: "https://datavisualization.cra.org/TaulbeeReports/2025/salaries.html"
accessed: "2026-10-18"
tier: 1
areas: ["The field"]
topics: ["AI safety hiring, role fit and retention"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Taulbee Survey 2025: Annual Report — Faculty Salaries

**Provenance.** Read the original HTML salary section, [methods](https://datavisualization.cra.org/TaulbeeReports/2025/methods.html) and [salary questionnaire](https://datavisualization.cra.org/TaulbeeSurvey/2025/Taulbee_Salary_Survey_2025.pdf). Checked Table S1 row/column alignment in HTML. No publication date shown; 2025 identifies the survey/pay reference year, not a verified issue date.

**Who is behind it.** CRA surveys computing academic units. This is institution-reported actual salary information, with aggregate or individual submission routes, rather than worker self-reports or job-post data. Its academic scope is broader than AI safety.

## Facts

- The salary section covers "134 units" (About this Data). Individual submissions are first converted to unit/role mean salaries and pooled with aggregate submissions. Original 2025 survey. ^f1
- Its displays concern "mean salaries per role" (All Salaries). Thus Table S1 medians below are percentiles across departmental role means, not medians of individual faculty. Original statistical definition. ^f2
- The questionnaire specifies "9-month salary in US dollars" for US units (Section B, PDF p.8; repeated p.10), effective 2025-07-10. It includes teaching/research supplements but excludes administrative supplements and summer support; Canadian units instead report twelve-month CAD. ^f3
- Table S1's "Assistant Professor" median is USD131,115 and "Postdoctorate" median USD67,000; the full CS-unit observations are transcribed below. Original table, 2025 reference date, accessed 2026-10-18. ^f4

|CS-unit role|Reporting units|Faculty represented|Median unit-role mean salary, USD / 9 months|
|---|---:|---:|---:|
|Assistant Professor|109|1,386|131,115|
|Associate Professor|107|1,140|149,579|
|Full Professor|108|1,792|205,116|
|Researcher|39|233|126,250|
|Postdoctorate|51|352|67,000|

## Views

No estimate of AI-specific compensation or of salary's effect on faculty exits in this section. ^v1

## Summary

The survey provides an academic comparator whose unit, pay period and exclusions are unusually explicit. Role and institutional type matter: the report separates CS, other computing units, public/private control and research classifications. This note uses CS-only Table S1, not Canadian-dollar tables or a pooled individual median. The report permits institutions to submit individual data or department-level aggregates; conversion to means makes departments, rather than people, the observations underlying its displayed percentiles. Nine-month salaries omit summer support, making direct division against annual industry cash or equity-inclusive total compensation misleading.

## Key numbers

2025-07-10 nominal USD salary reference date; 134 salary-survey units overall; role-specific denominators in Table S1 above.

## Methods and limits

Salary survey collection was October–December 2025 according to Methods & Sample. Respondents and item completion vary; the main survey's response denominator is different. Not restricted to AI researchers, elite institutions or AI safety. No cost-of-living, benefits or outside consulting normalization attempted.

## 2026-10-18 — codex-2 — gpt-6: doctoral supply and specialty counts

**Provenance.** Added the same annual report's [Doctoral Degrees](https://datavisualization.cra.org/TaulbeeReports/2025/doctoral.html), [Methods & Sample](https://datavisualization.cra.org/TaulbeeReports/2025/methods.html) and introduction. Read original tables and the primary/secondary specialty chart's embedded Plotly JSON. The chart tooltip labels are actual publisher data omitted by the helper's plain-text rendering. Kept the stable filename and earlier salary evidence. No publication date shown.

**Who is behind it.** CRA's 55th annual institutional survey; 141/226 main-survey units responded (62.3%). Trend panels now restrict comparisons to repeatedly responding units. This is original department-reported evidence and carries no estimate of safety interest or recruitability.

### Facts

- Methods assigns degree production and total enrollment to “previous academic year (2024-25)” and new students to 2025–26. These are different from the July 2025 salary reference date above. Original survey. ^c2-20261018-f1
- Figure D18.a's primary-specialty tooltip reads “Artificial Intelligence/Machine Learning” and “Total: 533”. Its 22 category counts sum to 2,233, including 514 Unknown and 168 Other; AI/ML is displayed as 23.9% of that individual-record base. Robotics/Vision is 81. Original 2024–25 awards; the full chart data are transcribed below. ^c2-20261018-f2
- Figure D18.b's separate AI/ML count is 123 in the “Secondary Specialty” tab. It is another attribute of the same doctorate records and must not be added to 533 to count people. Secondary specialty is unknown for 1,737 records (77.8%). Original 2024–25. ^c2-20261018-f3
- Table D1.a's degree-type totals are 1,909 CS, 141 CE and 148 information, totaling 2,198; “Computer Science” is the degree-column heading, while CS units account for 1,872 doctorates across degree types. These totals differ from the 2,233 individual-specialty/career records. The read report does not reconcile that 35-record gap, so the note does not divide specialty counts by the aggregate-table total. Original 2024–25. ^c2-20261018-f4
- Table D3.a has 962 “Nonresident” CS graduates, 50.4% of all 1,909 records, with 537 residents and 410 residency/race unavailable. Table D9.a instead displays the same 962 as 64.2% of 1,499 with known residency/ethnicity. This denominator change, rather than an assumed international-share collapse, must be preserved in comparisons with older reports. Original 2024–25 graduates; actual table cells checked. ^c2-20261018-f5
- Table D8.a's “Nonresident” row reports 9,714 CS enrollees (57.2% of 16,989), with 4,930 residents and 2,345 residency/race unavailable. Table D15.b separately describes all US-awarded computing PhDs: 935 industry, 488 academia, 44 government, 37 other/self-employed, 11 unemployed and 578 unknown. The 61.7% industry share uses 1,515 known employment types; it is not AI-specific. Original 2024–25. ^c2-20261018-f6
- The section cohort contains 63 units reporting the defining variables in every year 2020–2025, compared with 141 units in the 2025 full sample (“Section Cohort”). Cohort CS degrees rise from 897 in 2020 to 1,351 in 2025; this is not the cross-sectional all-unit CS total. Original fixed-cohort trend. ^c2-20261018-f7

### Views

- CRA attributes the production peak to large prior admissions cohorts and expects lower future awards as admissions cool (Doctoral Degrees Awarded). This is its lagged-pipeline interpretation, not a forecast calibrated to ML-specific training completion. ^c2-20261018-v1

### Summary

The latest report is valuable both for new specialty data and for a methodological change. It publishes primary and secondary specialty charts, allowing 533 AI/ML primary classifications to be kept separate from 123 secondary classifications. Those are observations in a 2,233-record individual-doctorate dataset, not all 1,909 CS degrees or the fixed-cohort trend counts. The new source-note addition preserves the full primary row so that Robotics/Vision, Unknown and Other remain visible.

Residency is particularly sensitive to denominators. One table reports 962 nonresidents as 50.4% of all CS graduate records; another uses the known-residency-and-ethnicity base and obtains 64.2%. Earlier Taulbee reports primarily display the latter style. The broad historical comparison therefore requires explicit counts and missingness rather than a direct comparison of printed percentages. The explanatory prose around D3.a contains residency percentages inconsistent with the actual rows; this addition follows the rows.

The report also separates fixed-cohort trends from all-respondent cross sections. Its 63-unit doctoral cohort produces a useful within-unit trend, but cannot be concatenated with old annual aggregate totals. Career outcomes now provide all-computing totals in the read section; those should not replace the AI-specific employment series in the Stanford Index. All three accounting distinctions matter when these sources are later used to estimate the field's potential recruitment pool.

### Key numbers

Figure D18.a, “Primary Specialty” tab; 2025 survey / 2024–25 awards. Rows come from exact tooltip strings and remain in the publisher's increasing-count order. ^c2-20261018-f8

|Primary computing doctorate specialty|Count|
|---|---|
|Hardware/Architecture|1|
|Information Security|1|
|Scientific/Numerical Computing|13|
|Information Systems|19|
|Social Computing/Social Informatics/CSCW|28|
|Operating Systems|37|
|Programming Languages/Compilers|42|
|High Performance Computing|57|
|Computing Education|58|
|Graphics/Visualization|60|
|Informatics: Biomedical/Other Science|61|
|Information Science|61|
|Networks|68|
|Software Engineering|73|
|Theory and Algorithms|76|
|Robotics/Vision|81|
|Databases/Information Retrieval|84|
|Security/Information Assurance|89|
|Human-Computer Interaction|109|
|Other|168|
|Unknown|514|
|Artificial Intelligence/Machine Learning|533|

### Methods and limits

No joint AI-specialty-by-residency table found. The 2,233 specialty-record base differs from the 2,198 degree-type aggregate; no explanation verified. Some prose disagrees with D3 and D15 cells; use the tabulated values explicitly recorded here. A 2015–2025 comparison also crosses the 2016 AI/ML label clarification, changing response samples and changed treatment of unknown demographics. None of these are global counts.
