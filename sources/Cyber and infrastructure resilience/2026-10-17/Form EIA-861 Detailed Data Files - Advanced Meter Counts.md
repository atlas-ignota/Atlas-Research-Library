---
type: "source"
kind: "dataset"
title: "Annual Electric Power Industry Report, Form EIA-861 detailed data files"
author: ["U.S. Energy Information Administration"]
issued: "2026-10-07"
publisher: "U.S. Energy Information Administration"
link: "https://www.eia.gov/electricity/data/eia861/"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Smart-meter remote switching, attack exposure and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Annual Electric Power Industry Report, Form EIA-861 detailed data files

**Provenance.** Read the EIA detailed-data page, downloaded its [2025 final ZIP](https://www.eia.gov/electricity/data/eia861/zip/f8612025.zip), and inspected the Advanced_Meters_2025.xlsx schema and numeric cells. Release dated 7 October 2026 on EIA's page. Also read the published [Electric Power Annual Table 10.05](https://www.eia.gov/electricity/Annual/table.php?t=epa_10_05.html), released 16 October 2025 and currently ending at data year 2024; replicated that table from the 2024 raw archive before calculating 2025. Found by targeted EIA searches. Different years and the published table are versions/views of this dataset, retained here.

**Who is behind it.** US federal statistical agency surveying the electric power industry. Utility reports, EIA adjustments and technology classifications support installed-meter statistics. They do not directly measure command authority, switch hardware or successful simultaneous reachability.

## Facts

- The published 2024 AMI total is “140,491,981” (Table 10.05, 2024 row, AMI Total column); all technologies total “168,085,999” (same row, Total column). As of calendar 2024; original EIA statistics, directly read in aligned HTML. Neither is a remote-disconnect-enabled count. ^f1
- Our calculation from the 2025 final workbook yields **147,093,020 AMI meters**, including **128,751,329 residential**, and **169,808,072 meters of all types** (States worksheet, year=2025, AMI M–Q and all-meter AF columns). The exact source header is “Number AMI”. As of calendar 2025; **Library calculation from original EIA data**, not a number quoted from a published 2025 national table. See reproducible method below. ^f2
- The inspected sheet includes “Number AMI” alongside AMR, home-area-network, standard and total meters, energy served, digital access and direct-load-control customers. It has no switch-enabled count or per-head-end field. As of the 2025 final dataset; original schema inspection and our inference about its limits, not an EIA claim that no remote-disconnect meters exist. ^f3

## Views

- No recommendation is extracted. Using installed AMI as remotely disconnectable supply would be an analyst inference unsupported by this dataset. ^v1

## Summary

EIA provides the best national denominator for installed advanced meters, but that denominator answers a different question from the number of controllable supply switches. Its published 2024 table counts 140.49 million AMI meters. The newer 2025 raw release yields 147.09 million under the calculation documented here. Neither the AMI definition nor the workbook schema establishes that all those meters include an enabled supply-disconnect relay, share one controlling role, or can be actuated together.

## Key numbers

| Data year and basis | Residential AMI | Commercial AMI | Industrial AMI | Transportation AMI | AMI total | All meters |
|---|---:|---:|---:|---:|---:|---:|
| 2024, published Table 10.05 and independently replicated raw sum | 123,019,799 | 16,529,599 | 940,214 | 2,369 | 140,491,981 | 168,085,999 |
| 2025, our raw-workbook calculation | 128,751,329 | 17,496,837 | 842,326 | 2,528 | 147,093,020 | 169,808,072 |

## Methods and limits

- Parse numeric cells from States worksheet rows with year 2025 (2,738 rows before ownership exclusion); sum AMI sector/total columns M–Q and all-meter total AF. Exclude ownership category Behind the Meter, retain utility 99999 EIA adjustments, and exclude the separate territories worksheet. Dots remain nonnumeric missing/not-applicable cells.
- The identical procedure for 2024 exactly reproduces every sector total and both national totals in Table 10.05. Scripts, raw workbooks and result files are retained in the run's downloads folder named in the lane log; no raw ZIP or scripts were placed in the published library.
- A state/balancing-authority utility row is not a meter-control domain. No count in this note is an enabled-switch or one-head-end-reachable population. Compare DOE's direct enabled-feature inventory: [[AMI and Customer Systems - Results from SGIG]].

## 2026-10-17 — codex-1 — gpt-6: reliability and outage-duration measures

**Provenance.** Read the same EIA detailed-data page's Reliability description and Electric Power Annual [Table 11.1](https://www.eia.gov/electricity/annual/html/epa_11_01.html), plus [Table 11.2](https://www.eia.gov/electricity/annual/html/epa_11_02.html) for reporting coverage. Table 11.1's raw HTML column groups and 2024 row were inspected to verify alignment. The raw-data page currently offers 2025 final files; the published reliability table inspected here still ends in 2024. This addition does not calculate 2025 reliability.

### Facts

- Reliability data are available from 2013 onward, for non-momentary interruptions. EIA states that utilities report indices "If collected" and permits "IEEE standards or any other method" (detailed-data page, Reliability). Original survey documentation, checked 2026-10-17. The overall survey's census frame does not establish complete, homogeneous reliability reporting. ^f-c1-20261017-rel1
- The IEEE 2024 all-events national row reports SAIDI "662.6" minutes/customer-year, SAIFI "1.531" interruptions/customer-year and CAIDI "432.7" minutes/interruption (Table 11.1). Without major-event days, the same displayed categories give 131.6, 1.065 and 123.6. Original EIA aggregation for calendar 2024; the all-events SAIDI is annual customer-average minutes, not an eleven-hour continuous outage experienced by every customer. ^f-c1-20261017-rel2
- For 2024 Any Method, all-events SAIDI is "611.3", SAIFI 1.521 and CAIDI 401.9; without major events these are 126.0, 1.043 and 120.8 (Table 11.1). Original 2024 aggregation. These differ from the IEEE-only series because the reporting populations/methods differ. ^f-c1-20261017-rel3
- IEEE major-event days exceed a utility-specific daily SAIDI threshold, Tmed, based on the preceding five years; non-IEEE major events are "self-determined by the reporting utility" (Table 11.1 notes). Original definition, accessed 2026-10-17; a major-event day is not simply every severe-weather day. ^f-c1-20261017-rel4
- The separate category "Loss of Supply Removed" excludes interruptions originating from high-voltage/bulk-system supply loss (Table 11.1 note). Its 2024 IEEE SAIDI is 646.1. Original aggregation as of calendar 2024. It is not the same filter as excluding major-event days. Do not infer the national upstream contribution by subtraction without matching respondent coverage. ^f-c1-20261017-rel5

### Views

- No new policy recommendation extracted. These indices report averages; they do not establish how many customers experienced a continuous interruption beyond one, three or seven days. That limitation follows from the published definitions and aggregation. ^v-c1-20261017-rel1

### Summary and key numbers

EIA-861 provides the long-running utility-reported baseline that should accompany reconstructed outage-duration distributions. SAIDI accumulates customer-minutes and divides by customers served; SAIFI measures interruption frequency relative to customers served; CAIDI gives an interruption-weighted restoration average. A customer can contribute several interruptions in a year. None is a percentile or customer-duration survival curve.

Table 11.1, **IEEE method**, with/without major-event days. SAIDI units are minutes per customer per year; SAIFI units are interruptions per customer per year:

| Year | SAIDI all | SAIDI without MED | SAIFI all | SAIFI without MED |
|---|---:|---:|---:|---:|
| 2014 | 236.2 | 114.2 | 1.257 | 1.038 |
| 2015 | 209.0 | 117.0 | 1.275 | 1.073 |
| 2016 | 268.4 | 119.8 | 1.327 | 1.082 |
| 2017 | 505.9 | 117.0 | 1.420 | 1.023 |
| 2018 | 349.2 | 121.4 | 1.340 | 1.051 |
| 2019 | 295.5 | 122.2 | 1.332 | 1.040 |
| 2020 | 456.1 | 116.0 | 1.385 | 1.013 |
| 2021 | 475.8 | 125.7 | 1.436 | 1.039 |
| 2022 | 333.0 | 131.1 | 1.426 | 1.090 |
| 2023 | 366.6 | 123.9 | 1.348 | 1.022 |
| 2024 | 662.6 | 131.6 | 1.531 | 1.065 |

### Methods and limits

Annual utility reports and national/state aggregation, with coverage and methodological differences. Table 11.2 exposes reporting percentages by state: for example, 2024 IEEE coverage differs substantially between states, and some displayed estimates exceed 100%, so it should not be assumed to be a perfectly reconciled census. The overall EIA-861 census description is distinct from availability of reliability reports. All-events, without-MED and loss-of-supply-removed series are different views; the latter two should not be conflated. County EAGLE-I data likewise cannot identify the upstream/downstream cause split unaided.

