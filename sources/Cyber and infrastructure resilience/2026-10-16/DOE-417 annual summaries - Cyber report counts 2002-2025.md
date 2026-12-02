---
type: source
kind: dataset
title: "Electric Disturbance Events (OE-417) Annual Summaries"
author: ["U.S. Department of Energy"]
publisher: "U.S. Department of Energy"
link: "https://doe417.energy.gov/"
accessed: 2026-10-16
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-grid cyber incident reporting and observed impacts"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DOE-417 annual disturbance summaries — cyber reporting rows

**Provenance.** Current DOE portal's public annual spreadsheet files for 2002–2025, fetched in this session with the library helper. The portal is a JavaScript shell; its public client links archives at /summaries/YYYY_Annual_Summary.xls before 2024 and .xlsx thereafter. Native spreadsheet cells, not flattened PDF text, were parsed and counted. Relevant PDF rows were independently rendered for alignment checks. This is one mutable dataset series with annual distributions, recorded in one source note. No issue date is assigned: coverage year and the 2024/2025 export generation date are not publication dates. DOE-417 annual summaries - Cyber report counts 2002-2025 - Full text preserves all annual cells and exact cyber-selected rows with source-row references.

**Who is behind it.** DOE's mandatory emergency/disturbance reporting system. Rows are submitted/released administrative records, not independent forensic determinations. Public categories can be provisional or inconsistent; GAO records DOE reclassifying seventeen initially suspected events in 2014–2018 to four cybersecurity-related events. The new portal exports have serious unresolved validity questions described below.

## Facts
- Native worksheets distinguish "Event Type" and, from 2015 in these files, "Alert Criteria". For 2019, neither event type contains cyber, but two alert-criterion rows do, including the March 5 sPower interruption (Sheet1 rows 55,187). Original DOE public records, snapshot October 16, 2026; the explicit annual counts below are Library calculations over these cells. ^f1
- The March 5, 2019 row gives "System Operations", actual-interruption cyber criterion, zero demand loss and zero customers. The original FOIA form independently corroborates the zero fields and repeated communications failures. Original DOE summary plus company submission; this is operational communications loss, not a documented blackout. ^f2
- The 2018 January 12 row pairs a cyber-interruption criterion with System Operations, 41 MW demand loss and 23,007 customers (Sheet1 row10). The 2021 January 23 row pairs "Cyber Event" with 29 MW and a physical-threat criterion (row20). These are reported values with conflicting/insufficient cause information; neither is confirmed here as maliciously caused load loss. Original worksheet cells; snapshot date above. ^f3
- The June 17, 2022 Illinois/Missouri row pairs a potential-impact cyber criterion with "Severe Weather" and 80,000 customers (Sheet1 row175; annual PDF p.18, row/column alignment visually checked). This is why a union of cyber-coded fields cannot be called a verified cyberattack outage count. Original internally inconsistent summary record. ^f4
- The 2024 export identifies "Total Records: 622" and 2025 identifies 426, both generated October 7, 2026. A February 8, 2024 Meade County, South Dakota row lists 50,000,000 customers with an OT cyber label (Annual Summary row113; PDF p.12 visually checked). The number is truly in the served file, not a shifted extraction column; its real-world validity is not established. ^f5
- The 2018 file repeats an identical Florida "02/28/2018" cyber-criterion row twice (Sheet1 rows25–26). All headline counts preserve source rows rather than silently deduplicating. Two identical published records do not establish two distinct incidents. Original dataset duplication, as served in this session. ^f6

## Views
- Missing/Unknown/N/A fields are preserved, overlapping categories are not added, and general loss-of-monitoring/control rows are not automatically classified cyber. ^v1

## Summary
Counting only Event Type would miss sPower and other cyber-triggered submissions listed as System Operations or Suspicious Activity. Conversely, counting every cyber Alert Criterion as a malicious attack would include suspected/potential events and inconsistent weather rows. The two fields therefore remain separate, with a third count for the union of rows selected by either field.

That is a raw reporting measure. It is not adjusted for the duplicate 2018 row, subsequent DOE reclassification, undetected events, multi-entity reporting, reporting changes or attack attribution. Before 2015 these spreadsheets do not supply the separate Alert Criteria column, so the early counts are text-label searches with a narrower observable field set. Zeros mean no selected rows in that export, not no cyber activity.

The 2024 and 2025 exports show much larger raw cyber-coded row counts and include many multi-selected categories and implausible impact entries. Their 622 and 426 totals match the file headers, but that checks parsing rather than reality. They are retained in the tables for transparency and retrieval, and are **unvalidated for an attack/outage base-rate calculation**. Exercise dates alone do not prove contamination: the GridEx VIII report describes a separate exercise DOE-417 tool. No evidence read establishes that exercise records entered these annual files, and no rows are excluded on that speculation.

The strongest established operational case in this reading is the independently corroborated sPower communication loss with zero reported load/customer loss. Other nonzero fields remain leads requiring underlying narratives or later adjudication.

## Key numbers — raw source-row counts

| Year | All published rows | Cyber in Event Type | Cyber in Alert Criteria | Either field (row union) |
| --- | --- | --- | --- | --- |
| 2002 | 23 | 0 | not supplied | 0 |
| 2003 | 61 | 1 | not supplied | 1 |
| 2004 | 93 | 0 | not supplied | 0 |
| 2005 | 83 | 0 | not supplied | 0 |
| 2006 | 91 | 0 | not supplied | 0 |
| 2007 | 78 | 0 | not supplied | 0 |
| 2008 | 149 | 0 | not supplied | 0 |
| 2009 | 97 | 0 | not supplied | 0 |
| 2010 | 123 | 0 | not supplied | 0 |
| 2011 | 307 | 6 | not supplied | 6 |
| 2012 | 196 | 3 | not supplied | 3 |
| 2013 | 174 | 2 | not supplied | 2 |
| 2014 | 214 | 3 | not supplied | 3 |
| 2015 | 143 | 0 | 0 | 0 |
| 2016 | 141 | 4 | 5 | 5 |
| 2017 | 150 | 0 | 3 | 3 |
| 2018 | 220 | 0 | 4 | 4 |
| 2019 | 278 | 0 | 2 | 2 |
| 2020 | 383 | 3 | 8 | 8 |
| 2021 | 387 | 7 | 5 | 7 |
| 2022 | 390 | 9 | 9 | 10 |
| 2023 | 348 | 4 | 4 | 5 |
| 2024 | 622 | 62 | 73 | 73 |
| 2025 | 426 | 42 | 43 | 43 |

The cyber-criterion column counts rows containing a cyber criterion, not the sum of checkboxes. The union also includes cyber Event Types with noncyber criteria. 2024 and 2025 are unvalidated served exports; do not interpret their increase as a verified increase in attacks. 2000/2001 .xls URLs returned the portal shell, not annual data, so those years are missing rather than zero.

### Counts by the form's own Alert Criteria

Exact cell strings are retained, including punctuation differences; a row selecting several criteria appears in several cells below. Do not sum these as distinct reports.

| Year | Source Alert Criteria containing cyber | Rows selecting that criterion |
| --- | --- | --- |
| 2016 | Suspected Cyber Attack | 2 |
| 2016 | Cyber event that could potentially impact electric power system adequacy or reliability | 3 |
| 2017 | Cyber event that could potentially impact electric power system adequacy or reliability | 3 |
| 2018 | Cyber event that causes interruptions of electrical system operations | 1 |
| 2018 | Cyber event that could potentially impact electric power system adequacy or reliability | 3 |
| 2019 | Cyber event that causes interruptions of electrical system operations. | 1 |
| 2019 | Cyber event that could potentially impact electric power system adequacy or reliability. | 1 |
| 2020 | Cyber event that could potentially impact electric power system adequacy or reliability. | 7 |
| 2020 | Cyber event that causes interruptions of electrical system operations. | 1 |
| 2021 | Cyber event that could potentially impact electric power system adequacy or reliability. | 3 |
| 2021 | Cyber event that causes interruptions of electrical system operations. | 1 |
| 2021 | Cyber Security Incident that was an attempt to compromise a High or Medium Impact Bulk Electric System Cyber System or their associated Electronic Access Control or Monitoring Systems | 1 |
| 2022 | Cyber Security Incident that was an attempt to compromise a High or Medium Impact Bulk Electric System Cyber System or their associated Electronic Access Control or Monitoring Systems | 1 |
| 2022 | Cyber event that could potentially impact electric power system adequacy or reliability | 6 |
| 2022 | Reportable Cyber Security Incident | 2 |
| 2023 | Cyber event that could potentially impact electric power system adequacy or reliability | 2 |
| 2023 | Cyber event that is not a Reportable Cyber Security Incident that causes interruptions of electrical system operations. | 1 |
| 2023 | Cyber Security Incident that was an attempt to compromise a High or Medium Impact Bulk Electric System Cyber System or their associated Electronic Access Control or Monitoring Systems | 1 |
| 2024 | Cyber event that could potentially impact electric power system adequacy or reliability | 31 |
| 2024 | Reportable Cyber Security Incident (as defined in the NERC Glossary of Terms) | 55 |
| 2024 | Cyber event that is not a Reportable Cyber Security Incident that causes interruptions of electrical system operations. | 3 |
| 2024 | Cyber Security Incident that was an attempt to compromise a High or Medium Impact Bulk Electric System Cyber System or their associated Electronic Access Control or Monitoring Systems | 30 |
| 2025 | Reportable Cyber Security Incident (as defined in the NERC Glossary of Terms) | 21 |
| 2025 | Cyber Security Incident that was an attempt to compromise a High or Medium Impact Bulk Electric System Cyber System or their associated Electronic Access Control or Monitoring Systems | 6 |
| 2025 | Cyber event that could potentially impact electric power system adequacy or reliability | 24 |

### Counts by the file's own Event Type

These are exact labels among the cyber-selected union, including source labels such as Other, System Operations and Severe Weather. No bespoke consolidated attack category is substituted.

| Year | Exact Event Type among rows selected by either field | Rows |
| --- | --- | --- |
| 2003 | Cyber Threat From Internet | 1 |
| 2011 | Suspected Cyber Attack | 6 |
| 2012 | Suspected Cyber Attack | 3 |
| 2013 | Suspected Cyber Attack | 1 |
| 2013 | Cyber Event with Potential to Cause Impact | 1 |
| 2014 | Suspected Cyber Attack | 3 |
| 2016 | Cyber Attack | 3 |
| 2016 | Cyber Event | 1 |
| 2016 | Other | 1 |
| 2017 | System Operations | 2 |
| 2017 | Suspicious Activity | 1 |
| 2018 | System Operations | 3 |
| 2018 | Suspicious Activity | 1 |
| 2019 | System Operations | 1 |
| 2019 | Suspicious Activity | 1 |
| 2020 | Suspicious Activity | 2 |
| 2020 | System Operations | 3 |
| 2020 | Cyber Event | 3 |
| 2021 | Cyber Event | 7 |
| 2022 | Cyber Event | 9 |
| 2022 | Severe Weather | 1 |
| 2023 | Cyber Event | 3 |
| 2023 | - Unknown | 1 |
| 2023 | - Cyber event (information technology) | 1 |
| 2024 | Weather or natural disaster | 1 |
| 2024 | Cyber event (operational technology) | 14 |
| 2024 | Unknown | 4 |
| 2024 | Cyber event (information technology) | 5 |
| 2024 | Unknown; Cyber event (operational technology) | 1 |
| 2024 | Physical attack; Suspicious activity; Cyber event (operational technology) | 3 |
| 2024 | Physical attack; Theft; Suspicious activity; Cyber event (operational technology) | 1 |
| 2024 | Physical attack; Transmission equipment failure | 1 |
| 2024 | Cyber event (information technology); Cyber event (operational technology) | 5 |
| 2024 | Physical attack; Vandalism; Cyber event (information technology); Cyber event (operational technology) | 1 |
| 2024 | Cyber event (operational technology); Generator loss or failure | 1 |
| 2024 | Physical attack; Cyber event (operational technology); Failure at high voltage substation or switchyard | 1 |
| 2024 | Physical attack; Cyber event (operational technology) | 2 |
| 2024 | Suspicious activity | 1 |
| 2024 | Suspicious activity; Cyber event (information technology); Cyber event (operational technology) | 2 |
| 2024 | Other | 2 |
| 2024 | Physical attack; Cyber event (information technology); Cyber event (operational technology) | 17 |
| 2024 | Physical attack; Suspicious activity; Cyber event (information technology); Cyber event (operational technology) | 1 |
| 2024 | Cyber event (operational technology); Operator action(s) | 1 |
| 2024 | Physical attack; Cyber event (information technology) | 1 |
| 2024 | Physical attack; Cyber event (information technology); Cyber event (operational technology); Other | 1 |
| 2024 | Unknown; Cyber event (information technology); Cyber event (operational technology) | 1 |
| 2024 | Operator action(s) | 1 |
| 2024 | Vandalism | 1 |
| 2024 | Cyber event;   - Information Technology;   - Operational Technology | 1 |
| 2024 | Cyber event;   - Operational Technology | 3 |
| 2025 | Cyber event;   - Operational Technology | 8 |
| 2025 | Cyber event;   - Operational Technology; Additional Information/Comments (limit 250 characters): | 6 |
| 2025 | Physical Attack;   - Arson;   - Explosive device; Threat of physical attack; Vandalism; Cyber event;   - Operational Technology | 1 |
| 2025 | Cyber event;   - Information Technology;   - Operational Technology | 13 |
| 2025 | Unknown; Cyber event;   - Operational Technology | 1 |
| 2025 | Threat of physical attack; Suspicious activity;   - Other; Cyber event;   - Operational Technology | 1 |
| 2025 | Suspicious activity; Cyber event;   - Information Technology;   - Operational Technology | 2 |
| 2025 | Suspicious activity; Cyber event;   - Operational Technology | 5 |
| 2025 | Unknown | 1 |
| 2025 | Suspicious activity;   - Surveillance; Cyber event;   - Information Technology;   - Operational Technology; Other; Additional Information/Comments (limit 250 characters): | 1 |
| 2025 | Suspicious activity;   - Trespassing or non-destructive intrusion; Cyber event;   - Operational Technology | 1 |
| 2025 | Physical Attack; Cyber event;   - Operational Technology | 1 |
| 2025 | Cyber event;   - Information Technology; Additional Information/Comments (limit 250 characters): | 1 |
| 2025 | Cyber event;   - Information Technology;   - Operational Technology; Additional Information/Comments (limit 250 characters): | 1 |

## Methods and limits
- Fetched and verified native workbooks for 2002–2025. Header positions are found by names, so column shifts after 2014 and 2023 are handled. Empty auxiliary sheets are not counted.
- Count one data row, not one affected state/customer/checkbox. Before 2015 rows are recognized by a leading event date; from 2015 by month labels. Some 2023 rows have blank event dates, so a date-only filter would incorrectly drop 32 published rows; the final method retains all 348 records.
- Select literal case-insensitive cyber in Event Type and separately in Alert Criteria. No inferred attribution from generic monitoring/control failures. Spreadsheet row numbers and exact cells are preserved in the companion and JSON/CSV evidence.
- Retain duplicates, Unknown, N/A and original times. Do not calculate downtime from start/end stamps as if it were continuous interruption; sPower is intermittent.
- DOE is a U.S. collection, including U.S. possessions; it is not a census of every North American operator. NERC's bulk-system population differs. Voluntary E-ISAC shares differ again and must not be added.
- Current form thresholds are in the existing DOE-417 note's October 16 cyber addition. Original 2019 form and current form have different criteria. Exact effective dates of every DOE revision remain missing; January 1, 2021 is independently verified for CIP-008-6, not assumed for each DOE field.
- Working files: [native-file manifest](../../../logs/codex-2-grid-cyber-20261016/doe-manifest.json), [counts](../../../logs/codex-2-grid-cyber-20261016/doe-counts.json), [selected rows](../../../logs/codex-2-grid-cyber-20261016/doe-cyber-rows.json), scripts in the same run folder. These are audit material, not additional independent sources.
