---
type: "source"
kind: "report"
title: "Resilient Electric Vehicle Charging (REV): Work Package 2 Report Prepared For National Grid ESO - The impact of Electric Vehicle charging on grid short term frequency and voltage stability, and cascade fault prevention and recovery"
author: ["Sygensys Ltd"]
issued: "2022-09"
publisher: "Sygensys Ltd; National Grid ESO"
link: "https://www.neso.energy/document/354911/download"
tier: 1
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability", "Electric-vehicle charging attacks, grid models and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Resilient Electric Vehicle Charging (REV): Work Package 2 Report Prepared For National Grid ESO - The impact of Electric Vehicle charging on grid short term frequency and voltage stability, and cascade fault prevention and recovery

**Provenance.** Read the operator-commissioned report's executive discussion, modelling description, caveats and pp.69/73. Source hosted by NESO, successor to ESO. Visually inspected p.69's chart and its separate MW, demand and frequency axes.

**Who is behind it.** Sygensys produced it for National Grid ESO with contributions from operators, networks, researchers and EPRI. Sygensys develops demand-management/storage technology and patented EV resilience solutions. The p.16 disclaimer says "it may not reflect the views of those organizations or the individual participants"; this is not necessarily ESO's formal position. Extreme cases can be illustrative rather than likely.

## Facts

- The project uses ESO's OLTA transmission model (400/275/132 kV, some distribution to 33 kV) and a separate OpenDSS network with about 150,000 LV connections: "there was no attempt at co-simulation or co-modelling" (p.15). Original methods, September 2022; short-term stability and wider operational issues are distinct. ^f1
- For 18 March 2022, p.69 labels a midnight demand reduction of at least 253 MW and a later "Demand step = 404MW" at 00:30, with 325 MW selected balancing action and 0.106 Hz frequency change at the latter boundary. The graph shows about 27,000 MW system demand, so 404 MW is approximately 1.5% (analyst graph-based calculation). Original historical example, September 2022; the report says the steps are not solely EV charging and infers selected balancing actions from their timing. ^f2
- Repeating WP1's FES2021-based future arithmetic, 12-26 million EVs in 2035 with 7 kW chargers and 2% simultaneous activation gives a nominal "between 1.7 and 3.6 GW" load step (p.73): 1,700-3,600 MW. This is capacity arithmetic, not a demonstrated compromise or a model-derived failure threshold. The passage does not specify concurrent 2035 system demand; using today's grid size as its denominator would misstate the scenario. ^f3

## Views

- Sygensys argues common-mode behaviour from tariffs, faults or malicious control can remove diversity, and randomization may still leave rapid multi-GW ramps. It recommends adapting modelling, device behaviour and regulations before mass deployment (summary, p.73). Its reasoning concerns plausible mechanisms; no universal safe MW number is established. ^v1

## Summary

REV studies the interaction between low-voltage chargers and the transmission grid, including short-term frequency/voltage behaviour and recovery. It is stronger operational context than an uncalibrated small-bus benchmark: the team had access to ESO modelling and expertise. It also identifies modelling gaps, including the lack of integrated transmission/distribution co-simulation.

The observed half-hour load steps are evidence that correlated demand already needs balancing. They were not cyberattacks, and the page does not isolate EVs' contribution. The forward EV-fleet arithmetic indicates plausible scale without establishing that this many devices would be reachable, charging, co-located or simultaneously responsive.

The report discusses control ecosystem failures, software/communications dependencies and restoration alongside deliberate manipulation. Its caveat on extreme scenarios and its non-endorsement statement are important when citing its warnings as an operator-commissioned assessment.

## Key numbers

- Observed 404 MW step / roughly 27,000 MW system demand: f2, visual check; approximately 1.5% calculated.
- Hypothetical 2035 1,700-3,600 MW steps: f3; contemporary scenario-wide demand not specified there.
- Approximately 150,000 LV connections in the separate distribution model: f1.

## Methods and limits

Model-based studies, operational examples and scenario reasoning; no compromised fleet demonstration, attack prevalence estimate or current 2026 operator tolerance envelope. Short-term results do not determine repair or restoration duration. Chart labels were checked visually; other plotted/table quantities are not inferred from flattened extraction.
