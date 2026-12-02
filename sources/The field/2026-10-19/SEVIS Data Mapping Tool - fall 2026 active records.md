---
type: source
kind: dataset
title: "SEVIS Data Mapping Tool Data — September and October 2026, with 2025 comparators"
author: ["U.S. Department of Homeland Security","Student and Exchange Visitor Program"]
publisher: "DHS Study in the States"
link: "https://studyinthestates.dhs.gov/sevis-data-mapping-tool/october-2026-sevis-data-mapping-tool-data"
accessed: 2026-10-19
tier: 1
areas: ["The field"]
topics: ["AI researcher education supply and international retention"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SEVIS Data Mapping Tool Data — September and October 2026, with 2025 comparators

**Provenance.** Original HTML tables for [September 2026](https://studyinthestates.dhs.gov/sevis-data-mapping-tool/september-2026-sevis-data-mapping-tool-data), [October 2026](https://studyinthestates.dhs.gov/sevis-data-mapping-tool/october-2026-sevis-data-mapping-tool-data), [September 2025](https://studyinthestates.dhs.gov/sevis-data-mapping-tool/september-2025-sevis-data-mapping-tool-data) and [October 2025](https://studyinthestates.dhs.gov/sevis-data-mapping-tool/october-2025-sevis-data-mapping-tool-data) read and parsed by actual table/header cells. One series note covers these editions. Counts below are this lane's column sums, not a published total row. Accessed October 19; tables identify months, not exact extraction days or release dates. Companion [mapping-tool explanation](https://studyinthestates.dhs.gov/sevis-data-mapping-tool) read.

**Who is behind it.** DHS/SEVP maintains administrative F/M student records, updated by institutions and the agency. Status records, education codes and revisions are distinct from an institutional enrollment census or a causal study.

## Facts

- September 2026 sums to 1,200,231 "Active Students" across 229 country/territory rows, versus 1,300,491 across 228 rows in September 2025 (each month's table, Active Students column). Original cells; reader's sums, accessed October 19, 2026. These are active-record stocks, not first-time arrivals. ^f1
- October 2026 sums to 1,192,572 "Active Students" across 229 rows, versus 1,283,240 across 228 in October 2025 (corresponding monthly tables/column). Derived matched-month change: −90,668, or −7.07%. Original cells, reader arithmetic, October 19 snapshot. ^f2
- October 2025 → October 2026 summed education columns: "Bachelors" 359,048 → 357,086; "Masters" 542,744 → 462,321; "Doctorate" 192,585 → 205,184 (those exact column headers). Derived changes: −0.55%, −14.82%, +6.54%, respectively. Original cells and reader sums; no specialty or new-student subdivision. ^f3
- October 2026 INDIA row reads 316,893 active records, 234,034 Masters and 41,729 Doctorate; CHINA row reads 220,157, 77,947 and 56,178, respectively ("Country of Citizenship" and named columns). Original row/cell data; accessed October 19. These are citizenship/education records, not AI researchers or unique new students. ^f4
- DHS says the mapping tool maintains information on "F and M students" and is updated "every month" (companion page, What is it?). Original agency description, accessed October 19. J exchange visitors and all nonvisa international students are not the population stated here. ^f5

## Views

No causal or hiring interpretation supplied by these tables. Apparent master's/doctoral divergence cannot identify movement between degrees, course enrollment, completion, practical training or H-1B substitution. ^v1

## Summary

These monthly administrative tables provide observed fall-2026 records before IIE's scheduled November survey release. Summing the original country rows yields a lower active-record stock in both September and October than in the matching 2025 months. For October, the decline is concentrated in the master's-coded stock, while doctoral-coded records rise and bachelor's-coded records change little. The country rows supply useful checks on aggregate computations and show that education-category trends differ within sending-country populations.

The unit and coverage constrain interpretation. Tables include primary/secondary, language and vocational categories, and do not break out new entrants, continuing enrollment or practical-training participants. They should not be presented as new higher-education enrollment, an OPT-excluded classroom count, the IIE international-student population, or unique individuals newly available to AI employers. The [2024 SEVIS report](https://www.ice.gov/doclib/sevis/btn/25_0605_2024-sevis-btn.pdf), whose methodology was also read, explicitly warns that one student can have multiple active records during a calendar year; its annual counts are not monthly stocks.

The extraction retained real HTML cell boundaries rather than relying on flattened text. Every row's gender sum, education-category sum and state/territory sum equals its Active Students value in all four editions. Country keys are unique within each table. Those checks establish transcription alignment, not the accuracy of underlying institutional reporting. No exact within-month extraction day appears in the pages read, and later database revisions remain possible. Arithmetic here describes the retrieved editions without identifying the fee's causal effect.

## Key numbers

| Edition | Active-record sum | Bachelors | Masters | Doctorate |
| --- | ---: | ---: | ---: | ---: |
| September 2025 | 1,300,491 | 351,107 | 566,246 | 196,458 |
| September 2026 | 1,200,231 | 343,172 | 488,037 | 207,095 |
| October 2025 | 1,283,240 | 359,048 | 542,744 | 192,585 |
| October 2026 | 1,192,572 | 357,086 | 462,321 | 205,184 |

All cells are this lane's sums over source country rows (f1–f3). September category sums are supplied here from the same checked tables; quote anchor is the exact named header. ^f6

## Methods and limits

Administrative monthly snapshots; full tables retained in the linked archive. Education fields are recorded categories, not verified current classroom attendance, research field, cohort or immigration outcome. Scripts and per-row checks are in the run working folder named in the log.
