---
type: "source"
kind: "dataset"
title: "Findings and Violations — Operating Reactor Historical Dataset and Data Dictionary"
author: ["Nuclear Regulatory Commission"]
publisher: "Nuclear Regulatory Commission"
link: "https://www.nrc.gov/sites/default/files/doc_library/cdn/data/reactors/operating/dataset/findings-violations.xlsx"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Regulatory change control for safety-critical systems"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Findings and Violations — Operating Reactor Historical Dataset and Data Dictionary

**Provenance.** Official XLSX dataset and companion dictionary reached from NRC's [data catalogue](https://www.nrc.gov/documents-reports/nrc-data) and [inspection-findings dashboard](https://www.nrc.gov/facilities-safety/operating-reactors/reactor-oversight-process-rop/inspection-findings-search-dashboard). Downloaded both with fetch-source, parsed workbook XML preserving cell coordinates; raw snapshots and scripts are under logs/codex-1-change-audits-20261016/. No publication date asserted: catalogue's May 13, 2025 update label is a snapshot label, not a work's original issue date.

**Who is behind it.** NRC's own findings/violations records. These document regulator outputs, not independently measured detection sensitivity. The live dashboard can be newer than the downloadable sheet; security details and recently unclosed findings have publication limitations.

## Facts

- NRC describes the file as covering findings and violations by “inspection procedure” and other attributes (catalogue, Findings and Violations; accessed October 16, 2026). The dictionary defines that field as “INSPECTION PROCEDURE ASSOCIATED WITH THE FINDING OR VIOLATION” (cells B4:C4). Original schema, not a count of decisions inspected. ^f1
- This downloaded sheet has 18,240 data rows and 23 columns. Issue-date serials span July 29, 1999–May 12, 2025; the catalogue describes coverage as since 2000. These are this run's reproducible cell-based counts, not NRC-published aggregate claims; “Issue Date” is the field label (header B1), not implementation or discovery date. ^f2
- Exact procedure-code “71111.17T” yields 4 rows for 2017, 1 for 2018, 1 for 2019, 2 for 2020, 4 for 2021 and 3 for 2022; the corresponding numbers with IsTraditionalEnforcement=1 are 0,0,0,0,2,1. Original data, calculations here; **15 rows, not 15 wrong screens**. See extraction table below. ^f3
- The catalogue/dashboard warns the Excel data “may be outdated” (dashboard, supporting-data note). No exact 71111.17T rows appear for 2023 through this snapshot's 2025 endpoint; this does **not** mean no 50.59 errors occurred. See [[NRC engineering inspection basis 2023 - 50.59 audits moved into 71111.21M]] for the January 2023 procedure change. ^f4

## Views

- NRC presents the dashboard as a way to trend regulator findings. Neither the dataset nor the dictionary represents it as a probability sample of operator change decisions; no sampled-decision, change-implementation or first-discovery field is supplied. ^v1

## Summary

The dataset is a practical index for locating original inspection reports. It contains procedure, issue date, report, type, title, docket/site, identifying organization, severity and accession fields. The accompanying dictionary confirms that a procedure is associated with a finding; it does not say each row is a unique failed operator decision. The file supplies neither inspections with no findings nor their sample sizes, and it has no direct denominator of screened-out changes. Consequently it cannot by itself estimate audit yield or the fraction of all incorrect screens detected.

The exact-code extraction below is deliberately limited. It counts records and traditional-enforcement flags without equating either with overturned decisions. Manual report checks illustrate why: Fermi's 2021 row is a design-control NCV, whereas Nine Mile Point's 2022 row records a prior-approval violation. A historic screening can be examined through a newer evaluation; more than one docket or finding/violation representation can describe one underlying event. Those relationships must be resolved from narratives before counting unique decisions.

There is also a coding discontinuity. Starting January 2023 the objectives of 71111.17T moved into 71111.21M. A modern collection must therefore search the successor and other procedures, and separately obtain zero-finding inspection reports. Filtering only the old code would falsely suggest the outcome vanished. The live dashboard and downloadable snapshot have different refresh schedules, so this extraction is frozen to the retrieved workbook.

## Key numbers

Exact-code calculations, using Year column S and Procedure column A, with no deduplication:

| Issue year | 71111.17T rows | Traditional-enforcement flag true | Distinct site/report pairs represented |
| --- | ---: | ---: | ---: |
| 2017 | 4 | 0 | 3 |
| 2018 | 1 | 0 | 1 |
| 2019 | 1 | 0 | 1 |
| 2020 | 2 | 0 | 2 |
| 2021 | 4 | 2 | 4 |
| 2022 | 3 | 1 | 3 |

Distinct reports here are **only reports having matching rows**, not all inspections. Raw legacy codes 7111102, 7111117A/B and 71111.17 also occur and are retained separately in the run's findings-counts.json; do not assume their scopes are identical across editions.

## Methods and limits

Workbook shared-string indices decoded from XML; worksheet cell references retained in the initial JSON. Header A1:W1 and dictionary rows 4–26 read. Scripts read-xlsx.ps 1 and tally-findings.mjs plus selected-findings.json preserve the extraction. Formula/table rendering was unnecessary because counts use underlying cells. No independent validation of every NRC record, no full census of 50.59 violations under other codes, no random sampling inference. Population error rate and detection sensitivity remain unavailable.
