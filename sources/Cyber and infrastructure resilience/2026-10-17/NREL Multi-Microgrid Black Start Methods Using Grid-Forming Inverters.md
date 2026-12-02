---
type: source
kind: paper
title: "Investigating Multi-Microgrid Black Start Methods Using Grid-Forming Inverters"
author: ["Fix, Elliott", "Banerjee, Abhishek", "Muenz, Ulrich", "Seo, Gab-Su"]
issued: 2023-01-16
publisher: "2023 IEEE Power & Energy Society Innovative Smart Grid Technologies Conference (ISGT)"
link: "http://dx.doi.org/10.1109/ISGT51731.2023.10066412"
doi: "10.1109/isgt51731.2023.10066412"
report-number: "NREL/CP-5D00-83956"
accessed: 2026-10-17
license: "https://doi.org/10.15223/policy-029"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Investigating Multi-Microgrid Black Start Methods Using Grid-Forming Inverters

## Provenance

Read the [official preprint](https://docs.nlr.gov/docs/fy23osti/83956.pdf), following NREL's blackstart bibliography and a minimum-resource patent lead. Same-work DOI verified with the helper. Three cover/notice pages precede five printed paper pages. No full text reproduced: the notice states "Permission from IEEE must be obtained for all other uses" (PDF p.2).

## Who is behind it

Siemens and NREL researchers; DOE SETO funding, including DE-EE0008769. Developer-led simulation.

## Facts

- External inverter control requires a "single on/off enable signal" (§I, p.1). Synchrobreakers compare local bus voltages and phase before enabled closure (§II, p.2). Original January 2023 design. ^f1
- Four buses and twelve averaged inverter models form the "simulation test setup" (abstract, p.1). Original January 2023 experiment; no physical restoration. ^f2

## Views

- Authors state "hardware testing is essential" (§V, p.5). They leave faults, blackout detection, protection, soft starts and unbalanced loads outside scope (§II, p.1). ^v1

## Summary

The proposed minimum-resource method connects microgrids while each has only one anchor inverter, adding others afterward. This reduces switching transients in the simulation. Minimum-resource refers to the energization sequence, not a proven minimum trusted computing base. Sensors, local controllers, breakers and enable authority remain trusted. The work complements the earlier hardware paper [[Autonomous Microgrid Restoration Using Grid-Forming Inverters and Smart Circuit Breakers]] but is a distinct study.

## Key numbers

Four buses/twelve inverters, as in f2. Table-derived thresholds and timing comparisons not retained without rendered alignment checks.

## Methods and limits

Simulation; reactive loading omitted. No hostile controls or measurements tested.
