---
type: source
kind: report
title: "2024 Misoperations Report"
author: ["WECC Protection and Control Subcommittee"]
issued: 2025
publisher: "Western Electricity Coordinating Council"
link: "https://www.wecc.org/sites/default/files/documents/progress_report/2025/2024%20Misoperations%20Report%20Final.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2024 Misoperations Report

**Provenance.** October 2025 report on 2024 performance; delegated NERC reader read technology analysis. Parent's subsequent PDF open failed. The [official summary](https://www.wecc.org/sites/default/files/documents/progress_report/2025/2024%20Misoperations%20Report%20Summary.pdf) is another presentation of this work.

**Who is behind it.** Regional protection experts assessing submitted utility events.

## Facts
- All 104 settings/logic/design incidents involved digital relays: "100%" (p. 11). Original WECC compilation, 2024. ^f1
- All "30" relay-failure/malfunction misoperations were unnecessary trips: 25 without faults, five during faults (pp. 16, 18). Original compilation, 2024. ^f2
- PCS "does not have access to a complete inventory" (p. 29). Original limitation, as of 2025. ^f3

## Views
- Shrinking legacy fleet shares with rising static or steady EM failure shares "could indicate a higher rate of failure" with aging (p. 17). Explicitly tentative; no measured exposure adjustment. ^v1

## Summary
This regional analysis strengthens the case for investigating aging legacy equipment. It does not convert the association into a measured technology-normalized rate. It also places configuration failures beside hardware failures, so a reader can see why these categories should not be collapsed into a single claim about reliability.

**Library interpretation:** the relevant alternative to a digital protection scheme is a specified legacy scheme, with its age, model, functions, testing and dependencies stated. Reusing old devices and manufacturing new independent hardware are different interventions. Evidence about an aging installed fleet should not silently become evidence about a newly built device, and evidence about one static design should not become a claim about every analog circuit.

A technology comparison should publish installed exposures and relevant operations, as well as changes in reporting and diagnostic capability. It should test whether the suspected aging effect persists within models and service conditions. An increased incident share can also occur if another category improves, even when the first category's absolute risk is unchanged.

For the mandate's cost assessment, unwanted trips belong in the ordinary-operation budget alongside missed protective actions and maintenance outages. Qualification should specify the circumstances in which the independent layer may remove equipment from service. This report gives useful leads for those tests, but it supplies neither a universal legacy multiplier nor a validated estimate of the proposed layer's incremental trip risk.

## Key numbers
- Hardware-failure incidents: 25 nonfault/5 fault unnecessary trips (^f2).

## Methods and limits
- Incident reports; incomplete fleet inventory (^f3).
- Internal inconsistency: p. 29's unknown-cause technology narrative conflicts with Figure 32 (p. 30). Do not use that narrative for a trend; the delegated reader flagged it.
