---
type: source
kind: dataset
title: "Data security incident trends — Data Security Incidents Trends Q1 2019 To Q4 2025"
author: ["Information Commissioner's Office"]
publisher: "Information Commissioner's Office"
link: "https://ico.org.uk/action-weve-taken/complaints-and-concerns-data-sets/data-security-incident-trends/"
accessed: 2026-10-15
license: "Webpage text: Open Government Licence v3.0; no separate workbook licence identified."
tier: 1
areas: ["AI security and control"]
topics: ["Cyber incident notification clocks and enforcement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ICO data security incident trends: reporting-time categories

**Provenance.** Parent read ICO's data-description/limitations page, inspected and reran delegated reader's workbook-analysis code, verified the file SHA256 and read all aggregate outputs. [Original workbook](https://ico.org.uk/media2/ng3pl21l/data-security-incidents-trends-q1-2019-to-q4-2025.xlsx) downloaded 2026-10-15. Dataset and readable guidance archived with ICO data security incident trends - Reporting-time categories 2019-2025 - Full text. Page update dates contradict the stated coverage; no publication date inferred. A further check found 3,372 observations labelled 2019 Q1, although the page says data start at Q2 2019; coverage here follows workbook labels and preserves that unresolved discrepancy.

**Who is behind it.** UK data-protection regulator releasing anonymised administrative data. The figures describe recorded reports, not independently observed incident onset or an adjudicated violation census. Calculation below is this lane's original analysis, not a percentage asserted by ICO.

## Facts

- Workbook field "Time Taken to Report" has four categories. Collapsing 206,140 expanded characteristic rows to 77,222 reference/year/quarter observations yields 29,750 (38.53%) in "72 hours to 1 week" or "More than 1 week", including 14,137 (18.31%) in the latter. Original lane calculation from ICO workbook, Q1 2019–Q4 2025; read/run 2026-10-15. **Recorded timing categories, not confirmed violations.** ^f1
- ICO warns that imputing midnight when only the discovery date is known can label timely reports outside 72 hours; serious cases transferred to another system may be omitted, and records generally reflect initial reports rather than later information (webpage, Limitations in this release: "reported on time"). Original methodological disclosure, read 2026-10-15. ^f2
- ICO warns that multiple characteristics expand one report across rows: "appear on multiple rows" (paragraph above supporting documents). Original documentation; raw row count is not the incident denominator. ^f3

## Views

- ICO cautions that the data cover discovered-and-reported events, recording practices changed, and errors/incomplete dates remain (Limitations). It does not publish a classification-delay estimate or interpret every long recorded interval as a violation. ^v1

## Summary

The recorded longer-time categories recur in every available year, at roughly 36–43% of observations. They establish a persistent reporting-delay signal worth investigating. They do not establish the true share of unlawful lateness: discovery timestamps, imputation, reportability and omitted cases all matter. In particular, a controller could report within 72 hours of its claimed awareness while having recognised the event too late; these category totals cannot resolve that pre-awareness process.

The archive preserves the particular workbook and calculation recipe so a future audit can distinguish revisions from analytical choices. Comparisons with DPC's 13% or HIPAA's entity-level ratings require different denominators and legal interpretations; they should not be presented as a ranking of regulatory success.

## Key numbers

| Year | Reference/year/quarter observations | In 72h–1week or >1week categories | Share | >1week |
|---|---:|---:|---:|---:|
| 2019 | 12,259 | 4,499 | 36.70% | 1,995 |
| 2020 | 9,702 | 3,555 | 36.64% | 1,626 |
| 2021 | 9,742 | 3,508 | 36.01% | 1,669 |
| 2022 | 8,798 | 3,712 | 42.19% | 1,761 |
| 2023 | 11,069 | 4,710 | 42.55% | 2,256 |
| 2024 | 12,195 | 4,841 | 39.70% | 2,273 |
| 2025 | 13,457 | 4,925 | 36.60% | 2,557 |
| Total | 77,222 | 29,750 | 38.53% | 14,137 |

All values are lane calculations from the archived XLSX (^f1), grouped by workbook Year rather than inferred breach year. Other categories total 30,171 (24–72h) and 17,301 (<24h); the 72h–1week category has 15,613 observations.

## Methods and limits

Parse XLSX shared strings and first worksheet; use columns A/B/C/K (BI Reference, Year, Quarter, Time Taken to Report). Collapse identical reference/year/quarter keys, asserting no conflicting timing value within a key; count categories once per key. Divide (15,613+14,137) by 77,222. One BI reference is reused across 2024 Q4 / 2025 Q1 with different timely categories; keeping both produces 77,222 observations, whereas reference-only deduplication yields 77,221 and the same rounded rates. This ambiguity is retained, not silently resolved.

Original workbook SHA256: `4179EFDAA3EA4EDBE41CAEF1AD3174F6D2A1454221138C588DF5C2D8BAAA7FA1`. Raw XML may contain encoded characters; relevant ID/year/quarter/timing fields were inspected through the script and output. No attempt to infer identities, adjudicate individual cases or repair discovery dates. No dataset-wide observed delay-in-significance measure.
