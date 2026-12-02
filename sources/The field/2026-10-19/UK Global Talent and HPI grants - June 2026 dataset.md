---
type: "source"
kind: "dataset"
title: "Entry clearance visa applications and outcomes detailed datasets, year ending June 2026"
author: ["Home Office"]
issued: 2026-08-27
publisher: "Home Office"
link: "https://assets.publishing.service.gov.uk/media/6a85c3741b45e4e555421eda/entry-clearance-visa-outcomes-datasets-jun-2026.xlsx"
accessed: 2026-10-19
license: "Open Government Licence v3.0"
tier: 2
areas: ["The field"]
topics: ["International researcher recruitment and talent visas"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Entry clearance visa applications and outcomes detailed datasets, year ending June 2026

**Provenance.** Original XLSX linked by the Home Office's immigration-system data-tables page. Downloaded with fetch-source and read directly as ZIP/XML, including shared strings, worksheet headers, field definitions, notes and the two selected visa subgroups. Aggregation scripts and row-level extracts are in the run folder named in codex-1's log. This is a library calculation from original data, not a quoted Home Office published total for these two routes.

**Who is behind it.** Home Office administrative entry-clearance statistics. This is the decision-making authority's dataset; it records administrative decisions rather than survey intentions or recruitment marketing.

## Facts
- The dataset covers "Outcomes of applications for entry clearance visas, 2005 to 2026 Q2" (Data_Vis_D02, A1). Notes specify "Data from Q1 2026 onwards are provisional" and "An outcome in a given quarter may relate to an application raised in a previous quarter" (Notes, B3–B4). Original release, published 27 August 2026. ^f1
- For Global Talent, summing rows labelled "Global Talent", "Main Applicant" and "Issued" gives **3,925** grants in 1 July 2025–30 June 2026, versus **3,832** in 1 July 2024–30 June 2025. Dependants are **2,571** and **2,734**, respectively. Original data, source-note calculation: Data_Vis_D02 columns G/H/I filter the subgroup, applicant and outcome; B selects quarters; J is "Decisions". Sum across nationality rows, without adding a total row. ^f2
- For HPI, the same filters using "High Potential Individual" give **1,999** main-applicant grants and **230** dependants in 1 July 2025–30 June 2026; the preceding twelve months give **1,793** and **216**. Original data, source-note calculation with the same columns and decision period. ^f3
- Calendar 2025 main-applicant grants are **3,903 Global Talent** and **1,867 HPI**; January–June 2026 gives **1,859** and **1,071**, respectively. Original data, source-note calculation on "Issued" decisions and "Main Applicant" rows. The half-year is the first complete half-year after the November 2025 changes, not an identified reform effect. ^f4
- "Nationality" means "Nationality of the visa applicant" (List_of_Fields, row 3). The field list contains no research discipline, AI occupation, prior US employment or residence. Original workbook field definitions as published August 2026. Nationality cannot substitute for prior location. ^f5

## Views
- No policy-effect estimate is supplied for these subgroup totals. The comparisons below are descriptive calculations from administrative decisions. ^v1

## Summary
This dataset supplies a measurable stage of uptake: overseas entry-clearance grants. An XML-based aggregation of Global Talent and HPI rows gives 3,925 and 1,999 main-applicant grants in the year ending June 2026, compared with 3,832 and 1,793 in the preceding year. Dependants are counted separately. Calendar 2025 and the first half of 2026 are also retained to make the decision windows explicit.

The new figures do not establish how many people entered, took research jobs, or remained in the UK. They exclude grants of permission to stay and in-country switches, which belong to a separate dataset. Global Talent also covers fields beyond academic research, while HPI is not restricted to researchers. Neither series can therefore be labelled AI-researcher recruitment.

The workbook's outcome quarter may follow an earlier application quarter, and 2026 observations are provisional. The year ending June 2026 straddles the November reforms. Even the subsequent half-year mixes applications of different vintages and cannot establish a causal effect. Nationality is available but previous country of residence or employment is not. The calculation is useful for route use, with separate researcher-endorsement and named-recruitment sources needed to address occupation and moves from the US.

## Key numbers
| Decision period | Global Talent main | GT dependants | HPI main | HPI dependants |
|---|---:|---:|---:|---:|
| July 2024–June 2025 | 3,832 | 2,734 | 1,793 | 216 |
| July 2025–June 2026 | 3,925 | 2,571 | 1,999 | 230 |
| Calendar 2025 | 3,903 | 2,750 | 1,867 | 250 |
| January–June 2026 | 1,859 | 1,192 | 1,071 | 122 |

All cells are source-note sums, not manually read headline totals; f2–f4. Two annual GT baseline totals also match the October 2025 assessment's quoted year-ending-June-2025 baseline. Its HPI baseline differs slightly from this later workbook, so keep vintages explicit.

## Methods and limits
Read actual cell coordinates, not flattened text. Data_Vis_D02: A year, B quarter, C nationality, D region, E visa group, F visa type, G subgroup, H applicant type, I outcome, J decisions. Only issued rows in the two named subgroups are summed; main and dependant cohorts are disjoint. Selected-row CSV retains original spreadsheet row numbers for replication. No visa-grant count here is a confirmed arrival, a unique researcher flow or an AI-specific total.
