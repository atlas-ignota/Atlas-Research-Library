---
type: "source"
author: ["Emerson"]
publisher: "Emerson"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Electronic Turbine Overspeed Protection"
issued: "2017"
report-number: "PWS_003700 [5]"
link: "https://www.emerson.kr/is/content/emerson/ko/corporate/shared-assets/documents/pws_003700-electronic-turbine-overspeed-protection.pdf"
tier: 1
---

# Electronic Turbine Overspeed Protection

**Provenance.** Original Emerson datasheet, fetched from its Korean corporate host; English document. Parallel reader read it; parent checked the architecture text. Complete reproduction permission was not established.

**Who is behind it.** Vendor technical and sales description; no independent hostile-controller experiment.

## Facts

- “The speed detector module operates independent of the Ovation controller.” (p.2). A dedicated onboard microcontroller compares measured speed with the configured overspeed setpoint. As of 2017; original vendor architecture claim. ^f1
- The governor communicates to these separate modules “for set point configuration and test purposes.” (p.2). Original vendor statement: operational independence does not imply configuration isolation. ^f2

## Views

- Emerson presents two-out-of-three overspeed voting and separate trip hardware as reliability improvements (pp.1–2). No quantified cyber-resistance claim. ^v1

## Summary

The described option is a separate programmable overspeed subsystem, connected to the Ovation governor for configuration/testing. It is neither ordinary governor application logic nor evidence of an immutable, air-gapped trip path. Final hydraulic voting/actuation and allowed engineering changes remain part of the protection chain to inspect.

## Key numbers

- Two-out-of-three trip voting (p.2).

## Methods and limits

Specification of an available design, not installed-fleet evidence; no independent boiler or generator electrical-protection layout.
