---
type: "source"
author: ["Yozallinas, John"]
publisher: "exida"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "IEC 61508 Functional Safety Assessment: Mark VIe PPRO Protection Module"
issued: "2013-11-01"
report-number: "GE 12-05-045 R001 V1R2"
link: "https://www.exida.com/images/upload_13/GE_12-05-045_R001_V1R2_Assessment_PPRO.pdf"
tier: 1
---

# IEC 61508 Functional Safety Assessment: Mark VIe PPRO Protection Module

**Provenance.** Original exida assessment; parallel reader read the report and parent checked product-description text. Complete reproduction permission was not established.

**Who is behind it.** General Electric contracted exida (§2.2, p.5). An external functional-safety assessor working for GE; independent organization does not mean independent hostile cybersecurity testing.

## Facts

- “The PPRO safety loop functions are independent from the Mark VIe control system and IONet.” (§3, p.10). Functions reside in “hardware circuits and FPGA” (same section). As of November 2013; original assessed product architecture. ^f1
- The subsystem provides overspeed, emergency-stop and “Trip Interlock contact input protection”, while communicating over non-SIL IONet (§3, p.10). Original architecture; communication capability is distinct from dependence of the safety loop on communications. ^f2

## Views

- exida finds SIL3 capability subject to application-level architectural and probability-of-failure checks (Management Summary; §4). This addresses the defined functional-safety assumptions. ^v1

## Summary

The assessed Mark VIe variant has a dedicated hardware/FPGA protective subsystem rather than ordinary main-controller application logic. FPGA programmability and non-safety communication still require engineering-access analysis; the report does not establish immutable wiring or resistance to malicious reconfiguration.

## Key numbers

- SIL3 assessment target; application conditions remain (§4).

## Methods and limits

Design/process audit, FMEDA and field-failure-data review. No hostile-control experiment, fleet inventory or generator/boiler protection layout.
