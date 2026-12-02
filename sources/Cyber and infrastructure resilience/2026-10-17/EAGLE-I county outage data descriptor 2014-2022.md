---
type: "source"
kind: "paper"
title: "A dataset of recorded electricity outages by United States county 2014–2022"
author: ["Brelsford, Christa","Tennille, Sarah","Myers, Aaron","Chinthavali, Supriya","Tansakul, Varisara","Denman, Matthew","Coletti, Mark","Grant, Joshua","Lee, Sangkeun","Allen, Karl","Johnson, Evelyn","Huihui, Jonathan","Hamaker, Alec","Newby, Scott","Medlen, Kyle","Maguire, Dakotah","Dunivan Stahl, Chelsey","Moehl, Jessica","Redmon, Daniel","Sanyal, Jibonananda","Bhaduri, Budhendra"]
issued: "2024-03-05"
publisher: "Scientific Data"
link: "https://doi.org/10.1038/s41597-024-03095-5"
doi: "10.1038/s41597-024-03095-5"
accessed: "2026-10-17"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electricity outage duration and restoration measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A dataset of recorded electricity outages by United States county 2014–2022

**Provenance.** Original EAGLE-I data descriptor, found by searches for the national county outage series. Read the [OSTI-hosted article PDF](https://www.osti.gov/servlets/purl/2324037), especially methods, data records and quality assessment. DOI metadata verified with the library bib helper. The linked dataset has since expanded through 2025; this paper documents the initial release, rather than the quality of every subsequent year.

**Who is behind it.** ORNL's EAGLE-I developers, with LANL, NREL and contractor affiliations. DOE's Office of Cybersecurity, Energy Security, and Emergency Response funded the work. Authors describe and validate their own operational data system and declare no competing interests (p.13).

## Facts

- The initial release records county-level customers out at 15-minute intervals during 2014–2022; the abstract states "15-minute intervals" (p.1). As of the 2024 release; original dataset documentation. Counts are observations at times, not individual customer outage histories. ^f1
- Coverage reached 456 utilities and 146 million customers, 92% of electric utility customers, in 2022: "146 million (92%)" (p.2). Original coverage estimate; small rural/municipal utilities are disproportionately absent. Coverage expands over time, making naive trends vulnerable to changing observation. ^f2
- Missing records are ambiguous: "Missing entries are either a customer outage value of zero or a gap in data collection; we do not distinguish between these cases." (Data Records, p.6). Original description as of release; an absent row cannot automatically establish restoration. ^f3
- Formal quality records do not extend over the entire series: "we lack formal records of data quality between 2014 and 2017" (p.11). DQI covers 2018–2022, by FEMA region/year. Original quality assessment as of 2024. ^f4
- Customer populations are modeled using EIA-861 utility totals, service territories and LandScan population (Methods, pp.3–5); the supplementary file is "MCC.csv" (p.6), describing modeled county customers as of 2022. Original constructed denominator, not a census of household identities. Customers can mean meters, buildings or facilities. ^f5
- Some manual emergency corrections are retained "without identification" (p.6). All released timestamps are "Coordinated Universal Time (UTC)" (p.6). Original version-specific documentation; unflagged corrections and collection failures affect reconstruction. ^f6

## Views

- Brelsford and colleagues present the series as unusually comprehensive but caution that changing utility populations and data quality influence accuracy across long periods and large areas (p.3). Their DQI is an aid to evaluating observations, rather than proof of constant nationwide coverage. ^v1

## Summary

EAGLE-I scrapes utilities' public outage maps, converts differing spatial formats to counties and aggregates customers reported without service. The descriptor explains how parsers, geographic allocation, manual corrections and coverage expansion produce the published observations. It documents an important national resource for locating long disruptions, but does not publish a national distribution of individual continuous customer outage durations.

The most consequential limit for restoration studies is the absence of customer identity. A county can report the same number out at two times while entirely different customers are affected. Missing rows also combine true zero outages with collection gaps. Short interruptions may fall between observations. Some geographic allocation uses polygon area rather than population, and customer denominators are modeled rather than directly observed at every county and date.

The paper's 92% coverage is a 2022 estimate; its quality index starts in 2018. Neither should be silently applied to the entire historical record or the subsequent 2023–2025 additions. It supplies no event-level cause field that independently identifies distribution faults versus upstream supply failures. Those classifications require joining other records.

## Key numbers

- 15-minute observations; 456 utilities, 146 million customers and 92% coverage by 2022 (f1–f2).
- DQI: 2018–2022; modeled county customer file: 2022 (f4–f5).

## Methods and limits

Self-reported utility outage maps; maintained parsers; heterogeneous spatial allocation; manually corrected historical records. County aggregate time series require assumptions to infer customer durations. Metadata and the accompanying data files are distinct works: see [[EAGLE-I recorded electricity outages 2014-2025 - dataset]]. The PDF extraction loses some ligatures; intact quoted passages above were checked in the read text.
