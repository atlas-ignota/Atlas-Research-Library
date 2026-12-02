---
type: "source"
kind: "dataset"
title: "Standing General Order on Crash Reporting: Public Incident Report Data, Definitions and October 2026 Snapshot"
author: ["National Highway Traffic Safety Administration"]
publisher: "National Highway Traffic Safety Administration"
link: "https://www.nhtsa.gov/laws-regulations/standing-general-order-crash-reporting"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Standing General Order on Crash Reporting: Public Incident Report Data, Definitions and October 2026 Snapshot

**Provenance.** Read NHTSA’s live documentation, current and archived data dictionaries, and all six CSV files downloaded 2026-10-17. Counts below are **this lane’s reproducible calculations**, not NHTSA-published crash totals. No raw working files were placed in the published library.

**Who is behind it.** NHTSA publishes company-submitted reports with administrative IDs and privacy/CBI redactions. The agency warns it generally reproduces submissions rather than verifying their completeness. Company reporting incentives, telemetry and disclosure practices differ.

## Facts
- NHTSA labels the current release “June 16, 2025 to September 15, 2026” (Download Data, read 2026-10-17): third amended order. The current dictionary’s change-log release is October 15, 2026. Archive dictionary says July 15, 2025 release covers reports through June 13, 2025, with a July 24 correction after “an internal review identified missing report information in the published dataset” (archive dictionary p.1). That is a **publication** defect, not proof companies failed to file. ^f1
- CSV counts use exact headers “Report ID,” “Report Version” and “Same Incident ID”. Row counts include versions; distinct report IDs represent filing families; nonblank incident IDs are an imperfect deduplication aid. No duplicate ID/version pairs occurred within either three-file period. All numbers in the following table were calculated from the downloaded files, without filtering occurrence date. ^f2

| File | Rows, including versions | Distinct report IDs | Distinct nonblank Same Incident IDs | Latest records lacking incident ID |
|---|---:|---:|---:|---:|
| current-ADS | 1595 | 1551 | 1550 | 0 |
| current-ADAS | 2574 | 2427 | 2417 | 1 |
| current-OTHER | 32 | 32 | 32 | 0 |
| archive-ADS | 2295 | 1899 | 1508 | 12 |
| archive-ADAS | 4027 | 2690 | 2661 | 23 |
| archive-OTHER | 3598 | 3571 | 46 | 3524 |

- “No New or Updated Incident Reports” accounts for **3,519** of archive-OTHER’s 3,571 latest filing families. These are nil returns, not crashes; most corresponding empty fields are expected. The archive spans the original/first/second editions; it is not a single-version cohort. Do not add the six row counts and call the result crashes. ^f3
- The table below counts fields in the **highest numeric version per Report ID, within each file**. Blank means empty/whitespace; unknown is a string containing “Unknown”; CBI means containing “CONFIDENTIAL BUSINESS INFORMATION”. For narrative, an incidental use of the word unknown is not a missingness measure, so that column is suppressed. A CBI marker can hide only part of a narrative; it does not prove the whole narrative was withheld. Exact published marker: “[REDACTED, MAY CONTAIN CONFIDENTIAL BUSINESS INFORMATION]” (both dictionaries, introductory redaction definitions). ^f4

| Latest-record cohort | Exact field name | Blank | Contains Unknown | Contains CBI marker |
|---|---|---:|---:|---:|
| current-ADS | Highest Injury Severity Alleged | 0 | 25 | 0 |
| current-ADS | Narrative | 0 | — | 11 |
| current-ADS | Within ODD? | 0 | 0 | 15 |
| current-ADS | Automation Feature Version | 0 | 0 | 44 |
| current-ADS | SV Precrash Speed (MPH) | 0 | 0 | 0 |
| current-ADAS | Highest Injury Severity Alleged | 0 | 2193 | 0 |
| current-ADAS | Narrative | 1 | — | 2216 |
| current-ADAS | Within ODD? | 0 | 58 | 2207 |
| current-ADAS | Automation Feature Version | 64 | 7 | 2141 |
| current-ADAS | SV Precrash Speed (MPH) | 280 | 0 | 0 |
| archive-ADS | Highest Injury Severity Alleged | 0 | 41 | 0 |
| archive-ADS | Narrative | 0 | — | 341 |
| archive-ADS | Within ODD? | 0 | 158 | 212 |
| archive-ADS | ADAS/ADS System Version | 206 | 0 | 297 |
| archive-ADS | SV Precrash Speed (MPH) | 19 | 0 | 0 |
| archive-ADAS | Highest Injury Severity Alleged | 0 | 2194 | 0 |
| archive-ADAS | Narrative | 0 | — | 2377 |
| archive-ADAS | Within ODD? | 5 | 204 | 2362 |
| archive-ADAS | ADAS/ADS System Version | 174 | 1 | 2336 |
| archive-ADAS | SV Precrash Speed (MPH) | 369 | 0 | 0 |

- CBI-eligible fields are automation version, ODD status and narrative; PII handling separately removes VIN’s last six digits and exact calendar days. NHTSA says initial information may be incomplete and entities are “not required to take additional steps to gather further details” (FAQ, completeness). Missingness is not automatically unlawful reporting. ^f5
- NHTSA warns missing/wrong VIN data can make incident IDs “unavailable, inaccurate, or different between versions” (Additional Info on Data Files). It also says older ADS/ADAS equipment labels were sometimes wrong; current grouping uses automation system engaged. Therefore even incident-ID counts are not independently verified unique-crash totals. ^f6

## Views
- NHTSA advises against manufacturer safety comparisons using raw totals: miles, fleet size, operating domain and probability of learning of a crash are absent or unequal. ^v1

## Summary
This snapshot makes the database’s different forms of incompleteness visible. In current L2 data, severity is explicitly unknown in 2,193 of 2,427 latest reports, while narratives carry CBI markers in 2,216. These are different barriers to analysis. ADS has far fewer unknown-severity and CBI-marked narrative records in this snapshot; that does not establish greater safety. Archive hardware/software blanks cannot be interpreted uniformly because those fields were added with the 2023 form revision. Multiple filing versions and nil monthly returns inflate row counts, while incident identifiers can fail to merge or identify cases correctly.

## Key numbers
- Tables give exact denominators, period and selected fields. They describe the public release, not unseen regulator-held values or the number of qualifying events that occurred.

## Methods and limits
PowerShell Import-Csv, grouping by Report ID and maximum numeric Report Version. Files validated as CSV with expected headers; duplicate ID/version pairs checked. Selected field counts verified from data-summary.json. No causal, exposure-adjusted or capture-recapture analysis. “Unknown” counts are simple string matches, not independent coding. No personal data transcribed. Dictionaries: [current](https://static.nhtsa.gov/odi/ffdd/sgo-2021-01/SGO-2021-01_Data_Element_Definitions.pdf), [archive](https://static.nhtsa.gov/odi/ffdd/sgo-2021-01/Archive-2021-2025/SGO-2021-01_Data_Element_Definitions.pdf). CSV URLs use the same directories and SGO-2021-01_Incident_Reports_ADS.csv, _ADAS.csv and _OTHER.csv. Tables retain file membership rather than reclassifying individual records.
