---
type: "source"
kind: "report"
title: "Fiscal Year 2020 Congressional Budget Justification and Annual Performance Plan; Fiscal Year 2018 Annual Performance Report"
author: ["U.S. Securities and Exchange Commission"]
issued: "2019-03-18"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/secfy20congbudgjust.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Regulation SCI systems oversight and enforcement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Fiscal Year 2020 Congressional Budget Justification and Annual Performance Plan; Fiscal Year 2018 Annual Performance Report

**Provenance.** SEC budget/performance report, found by following searches for SCI outage statistics. Read printed p. 112, Performance Indicator 1.2.3, and its footnote; rendered the PDF page and visually checked every table row/column. Publication date is listed in the SEC reports index. The FY2019 report was also checked but is a separate annual work, not another edition of this report.

**Who is behind it.** The SEC reports its own performance. OCIE owns this indicator; the stated data source is reporting pursuant to Regulation SCI. The report itself discloses a change in the reporting population and event definition.

## Facts
- The indicator measures the “Percentage of market outages” corrected within specified periods (printed p. 112, Indicator 1.2.3). The table gives the following shares; each row was checked visually against FY2013–FY2018 columns. Original SEC performance data, published March 2019; these are resolution-speed shares, not outage counts. ^f1

| Corrected within | FY2013 | FY2014 | FY2015 | FY2016 | FY2017 | FY2018 actual |
|---|---:|---:|---:|---:|---:|---:|
| 2 hours | 80% | 80% | 63% | 41% | 49% | 40% |
| 4 hours | 86% | 85% | 77% | 54% | 58% | 63% |
| 24 hours | 98% | 96% | 96% | 71% | 83% | 88% |

- Footnote 1 says FY2013–FY2015 figures came from voluntary ARP, whereas SCI replaced that reporting program during FY2016: entities were now asked to report “disruptions” instead of outages (p. 112). As explained March 2019; original methodological caveat. This fiscal reporting transition is distinct from the legal effective date in February 2015. ^f2
- The footnote warns: “Disruptions are a broader list of events that may have resulted in longer periods of event duration”; it also identifies “a significant increase in the number of entities now being required to report” (p. 112, fn. 1). As explained March 2019; original caveat about both event scope and reporting population. ^f3

## Views
- The SEC describes the indicator as gauging how quickly outages are resolved so market activity can resume. It does not claim the table estimates SCI's isolated impact on outage frequency or duration. ^v1

## Summary
The report contains a rare official quantitative series spanning the period before and after SCI implementation. It tracks the fraction of reported market disruptions resolved within two, four and twenty-four hours, rather than how many occurred. In FY2018, the respective shares were 40, 63 and 88 percent. Earlier figures are shown in the Facts table.

The series contains a substantial measurement break. FY2013–2015 used voluntary ARP reporting; SCI then captured broader disruptions and more entities. Consequently, the lower post-implementation proportions cannot be interpreted as proof that SCI worsened outages. Conversely, improvement within a later window would not, by itself, establish that the rule caused it. The report supplies neither the underlying event counts nor an adjustment to put the earlier and later populations on a common basis.

This is useful empirical material precisely because its limitation is explicit. It can anchor a review of what the regulator published about system performance while preventing substitution of resolution percentages for incident counts or causal treatment effects.

## Key numbers
- FY2018: 40% within two hours, 63% within four, 88% within twenty-four (p. 112, visually verified).
- FY2013: 80%, 86%, 98% respectively, under the earlier reporting regime.

## Methods and limits
Only the relevant performance page was read closely. Percentages use a changing event/population definition and have no published denominator on this page. No outage incidence, total duration, severity adjustment, exposure denominator or control group is supplied. The older FY2019 report, printed p. 98, extends the series to FY2012 but does not solve comparability.
