---
type: "source"
kind: "report"
title: "ProTech-GII Overspeed Protection Device: Installation and Operation Manual"
author: ["Woodward, Inc."]
issued: "2020-10"
publisher: "Woodward"
link: "https://www.woodward.com/products/wp-content/uploads/sites/3/2024/08/26545_G.pdf"
report-number: "26545, Revision G"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Turbine protection and digital control dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ProTech-GII Overspeed Protection Device: Installation and Operation Manual

**Provenance.** Woodward's official 164-page PDF; read architecture, communications and configuration sections directly. File revision, rather than upload date, supplies the date. Complete reproduction permission was not established.

**Who is behind it.** Manufacturer's installation manual and safety claims; no adversarial independent test.

## Facts

- The trip unit has “three independent modules” (printed p.12); outputs can be independent or voted two-out-of-three. As of October 2020; original product specification. ^f1
- DCS Modbus control can be disabled; when enabled it permits reset and test commands only: “commands only” (p.64). Settings changes use the separate serial service port and configuration tool; downloads require a tripped module (p.114). Original specified interfaces. ^f2

## Views

- Woodward requires the overspeed shutdown device to be “totally independent of the prime mover control system” (Warnings, p.6). This is an installation requirement, not a census or hostile-access validation. ^v1

## Summary

The design provides a separate programmable overspeed device rather than relying on governor software. Its application diagrams distinguish governor/DCS and trip hardware (pp.14–15). Modbus monitoring must not be confused with arbitrary setpoint-writing authority. Service-port access, configuration copying between modules and final hydraulic actuation still require assessment.

## Key numbers

- Three modules; two-out-of-three voting option (p.12).

## Methods and limits

Vendor architecture; no fleet prevalence, generator electrical protection or boiler protection evidence.
