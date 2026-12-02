---
type: "source"
kind: "report"
title: "Diminishing Manufacturing Sources and Material Shortages: Cost Metrics"
author: ["Defense Standardization Program Office"]
issued: "2015"
publisher: "U.S. Department of Defense"
link: "https://www.bis.gov/media/documents/dmsms-cost-metrics-report-2015-final.pdf"
accessed: "2026-10-16"
license: "Distribution Statement A; approved for public release March 24, 2015; distribution unlimited"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Sustaining legacy components and independent replacement supply"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Diminishing Manufacturing Sources and Material Shortages: Cost Metrics

**Provenance.** DSPO report analyzing BIS’s March–June 2014 survey, found through BIS’s official completed-assessments index. Read the report and definitions; checked Table 3 (p.11) and both pages of Table 8 (pp.16–17) against original page images. BIS and SD-22’s bibliography identify February 2015; the PDF’s release notice is dated March 24, 2015. Full text: DMSMS Cost Metrics - DSPO 2015 - Full text.

**Who is behind it.** DSPO commissioned the work; Commerce/BIS administered the survey and LMI cost/survey experts processed it (p.1). Practitioner budgeting research by the bodies responsible for DMSMS management, using government and industry self-reports. The report assumes representativeness from expert respondent selection rather than establishing a probability sample.

## Facts

- The decisive exclusion is explicit: “Material costs for purchasing parts are not included in cost calculations” (p.14, footnote 12). Costs include engineering/design and one-time implementation elements, not the purchased lifetime inventory, recurring part production or a decades-long supply budget. Original survey specification, 2015. ^f1
- The survey yielded “a final set of 28 qualified responses” (p.4) and “A total of 4,562 issues were reported” (p.10). Respondents reported solutions implemented in the preceding two years (p.3). Original 2014 data analyzed in 2015. ^f2
- The table headed “DMSMS Resolution Average Costs and Confidence Intervals” gives the values below (Table 8, pp.16–17; sample sizes from Table 3, p.11). Original 2014-survey analysis, published 2015; each row/column visually verified. **Dollar base year is not stated in the report**: retain as reported survey USD, rather than labeling them constant FY2015 dollars. ^f3

| Resolution | Reported cases | Mean resolution cost | 95% confidence limits for mean |
| --- | ---: | ---: | ---: |
| Approved parts | 1,539 | $1,028 | $900–$1,100 |
| Life-of-need buy | 666 | $5,234 | $4,600–$5,900 |
| Simple substitute | 1,500 | $12,579 | $11,900–$13,200 |
| Complex substitute | 410 | $25,410 | $14,800–$36,000 |
| Extension of production or support | 98 | $25,472 | $14,000–$36,900 |
| Repair, refurbishment, or reclamation | 40 | $65,015 | $21,300–$108,700 |
| Development of a new item or source | 127 | $655,411 | $437,600–$873,200 |
| Redesign—NHA | 138 | $1,092,856 | $900,300–$1,285,400 |
| Redesign—complex/system replacement | 44 | $10,287,964 | $7,142,100–$13,433,800 |

- Production extension can involve “long-term agreements to procure specific quantities of parts” (Table 9, p.23). Its one-time setup cost belongs in the metric, but purchased quantities do not. New-source development bundles emulation, reverse engineering, technical-data acquisition and some redesign routes (same table); the $655,411 mean is not a standalone IP acquisition price. Original definitions, 2015. ^f4
- The report recommends future collection of “average time measurements of resolutions” (§5.3, p.20); this survey supplies **no comparable repeat-order delivery lead-time series or unit-price table**. Original report scope, 2015. ^f5

## Views

- DSPO/LMI recommends regular reporting of cost data rather than occasional difficult surveys, and less granular cost breakdowns because respondents cannot reliably provide the requested detail (§§5.2–5.3, p.19). ^v1
- The team warns that using the next more expensive feasible resolution to calculate cost avoidance can produce very large claimed savings across the gap between $65,015 repair/reclamation and $655,411 new-item/source development; it recommends revisiting the method (§5.4, p.20). These are not observed cash savings. ^v2

## Summary

The report is the direct source of the resolution-cost averages used in later SD-22 editions. It expands the earlier electronics-centered survey to electrical and mechanical parts, materials and software, and records environment and component/assembly characteristics. Respondents could combine multiple similar incidents into a row and report average costs, so the analysis weights reported costs by incident counts. Data cleaning clarified scope, corrected averages and classifications, removed unrelated incidents and excluded procurement/non-implementation costs.

Its most useful result is a nine-category set of mean engineering/design and implementation costs with confidence intervals. A life-of-need buy averages $5,234 and production extension $25,472, but neither figure buys the stock or funds decades of manufacturing. New-item/source development averages $655,411 and complex/system replacement $10,287,964, with substantial heterogeneity. The broad new-source category does not isolate design-rights acquisition, analog reproduction or programmable emulation.

The sample contains 4,562 issues from 28 qualified organizational responses, not 4,562 independent suppliers. Cases cluster by respondent and can be reported in groups. The reported confidence bands estimate means under the report’s assumptions; they do not establish that 95% of individual future resolutions will fall inside them. Most importantly for a workshop cost comparison, these observations concern different parts and conditions. They cannot identify the cheapest method for a particular relay bill of materials, and the report does not state a normalized dollar base year. Use the explicitly FY24-adjusted table in [[DMSMS Management Guidebook SD-22 - DoD 2026]] when that common vintage is required, while retaining its separate judgment-based changes.

## Key numbers

- Checked case counts, means and confidence bounds: table above (Tables 3 and 8).
- Material/unit prices, minimum purchase quantities, annual line-retention charges, repeat-order lead times and multidecade programme budgets: not reported as separate cost metrics.

## Methods and limits

More than 50 organizations contacted, 35 responses, 28 qualified (p.4). Reports can mix actual and estimated costs; homogeneous incidents may be averaged within one response. The source’s representativeness assumption and changing resolution definitions limit cross-survey trend claims. Table 9’s new-source bundle can introduce software or programmable parts; nothing in this metric certifies a reproduction as nonprogrammable.

## 2026-10-16 — codex-2 — gpt-6 — Escher import check

Imported the matching Escher draft into this existing work. Two original passages checked; this is a selected verification and addition, not a new independent study. Read original: https://www.bis.gov/media/documents/dmsms-cost-metrics-report-2015-final.pdf.

- More than 50 organizations contacted, 35 responded, 28 responses qualified. Survey administered March–June 2014. These are responses, not 28 independent randomly sampled DOD systems. Exact wording: "28 qualified responses" (§2.1, printed p.4, survey administration paragraph). As of 2014 survey, 2015 report; original source account ^f-c2-import52-1
- Cleaned dataset contains 4,562 reported issues, 1–702 issues per row. §4.3.1 p.15 explicitly weights means by issue counts. Exact wording: "264 rows of data" (§4.2, printed p.10, opening paragraph). As of 2014 survey; original source account ^f-c2-import52-2

Metadata correction:15-S-1196 is the public-release clearance case, not a report number. The approved-for-public-release date2015-03-24 is not asserted as an exact publication date. The existing2015 year, visually checked tables, topics and full-text link are retained.
