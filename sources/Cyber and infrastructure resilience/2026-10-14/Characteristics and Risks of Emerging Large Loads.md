---
type: "source"
kind: "report"
title: "Characteristics and Risks of Emerging Large Loads"
author: ["North American Electric Reliability Corporation"]
issued: "2025"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/whitepaper-characteristics-and-risks-of-emerging-large-loads.pdf"
accessed: "2026-10-14"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Characteristics and Risks of Emerging Large Loads

**Provenance.** LLTF July 2025 white paper found through NERC's action-plan page. Read executive summary and targeted ride-through, frequency, forced-oscillation and cyber sections; not a claim to have read every planning appendix.

**Who is behind it.** NERC's industry task force. It combines operator experience, engineering judgment and cited studies; several illustrative figures and historical examples are repeated sources.

## Facts
- The report explicitly limits its cybersecurity discussion to "theoretical situations" (printed p.36). As of July 2025; original statement of scope, not demonstrated malicious incidents. ^f1
- It reports a 2023 Midwest data-center forced oscillation at 1 Hz with 11-Hz ringdowns: "inadvertently perturbed" (p.30). As of the report; repeats EPRI workshop material ([cited event page](https://www.epri.com/events/539b60d7-57da-42529968-fb1754ee3b66)), not independently read here. ^f2

## Views
- LLTF warns that rapid tripping or ramping under hostile control, and loss of utility communications, could affect bulk-system reliability (p.36). It supplies no attack likelihood or demonstrated intrusion. ^v1
- It treats recovery behavior, inertia, downward response and electrical location as determinants of risk, rather than facility MW alone (pp.22–24,29–30). ^v2

## Summary
The taxonomy distinguishes a demand step, voltage-sensitive transfer, converter interaction and workload-produced forced oscillation. Common electrical exposure can synchronize independent sites without shared cyber control. A malicious-control scenario could use the same physical pathways, but the paper establishes possibility rather than attacker access or success. Its July 2024 example repeats the earlier NERC incident review; these are not independent incident observations.

## Key numbers
- 1-Hz forcing / 11-Hz ringdown example (p.30); 1,500-MW Virginia transfer (pp.23–24, repeating the incident review).

## Methods and limits
- Qualitative synthesis, not a validated risk model. Its 60.053-Hz Virginia trace differs from the incident review's 60.047 Hz; retain source-specific values. A citation's Dominion title versus the text's Midwest description remains unresolved.
