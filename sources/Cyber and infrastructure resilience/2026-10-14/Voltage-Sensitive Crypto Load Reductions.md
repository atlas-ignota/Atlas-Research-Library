---
type: "source"
kind: "report"
title: "Incident Review: Voltage-Sensitive Crypto Load Reductions"
author: ["North American Electric Reliability Corporation"]
issued: "2026-01-09"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/our-work/reports/event-reports/incident_review_considering_voltage-sensitive_crypto_load_reductions.pdf"
accessed: "2026-10-14"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Incident Review: Voltage-Sensitive Crypto Load Reductions

**Provenance.** NERC's ten-page original incident review, linked by the July FERC order; official PDF read across event, mechanism, recovery and recommendations sections. Its internal publication date is January 9, not the website's January 13 modification date. Companion: Voltage-Sensitive Crypto Load Reductions - Full text.

**Who is behind it.** NERC Event Analysis synthesizes ERCOT observations and interviews with crypto facility owners/operators. Its remit is reliability improvement; this is not an independent equipment certification study.

## Facts
- ERCOT identified 26 indirect-loss events above 100 MW during January 2023–September 2025. Quote: "26 LEL ride-through events" (p.2). As of 2025-09; original operator-derived incident series, not 26 AI-center events. ^f1
- Observed consumption reductions ranged approximately 17–95%; one 0.844-pu single-phase dip caused a 19% reduction. Quote: "17% to 95%" (p.2). Same observation window; original. ^f2
- In one example, two sites lost 51.7 and 37.7 MW, with roughly two-hour and five-minute restoration respectively. Quote: "nearly two hours" (p.4, Table 1). Date not specified; original examples. ^f3
- One cooling-drive undervoltage threshold was 0.96 pu; a 50-ms sag lost cooling. Quote: "0.96 p.u." (p.8). As reported 2026-01-09; original event analysis. ^f4
- No recorded crypto recovery jumped instantaneously back to full demand. Quote: "In no recorded instance" (p.9). As reported 2026-01-09; bounded to this incident record. ^f5

## Views
- NERC recommends coordinated IT/cooling protection, review of neutral-overcurrent behavior, transformer configurations, and representation of constant-power supply behavior (pp.8–10). These are engineering recommendations, with no quantified efficacy test. ^v1

## Summary
Crypto sites generally lack the UPS and backup arrangements of conventional data centers. Their power supplies can draw more current during sags, provoking overcurrent trips; single-phase dropout can also create neutral imbalance that trips a whole site. Cooling drives can determine facility-wide ride-through. Recovery usually requires restarting equipment, unlike an already-running UPS-supported center reconnecting its input. These distinctions prevent treating all computational loads as one dynamic model.

## Key numbers
- 26 events above 100 MW; 17–95% reductions; example recovery five minutes versus nearly two hours (pp.2,4; Facts above).

## Methods and limits
- Descriptive selected incidents, interviews and electrical traces; no comprehensive incident denominator or general attack probability. The later future-dated draft extends the ERCOT series to April 2026; it does not contradict this earlier cutoff.
