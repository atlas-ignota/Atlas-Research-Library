---
type: topic
title: "Grid EMP risk studies and hardening implementation"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Grid EMP risk studies and hardening implementation

**Scope.** Federal EMP policy outputs, early- and late-time grid susceptibility studies, hardening research portfolios, installed pilots and their cost/status limits. [[HEMP hardening standards, decay and cost]] covers enclosure standards, upkeep and qualification; [[State grid-security mandates and implementation]] covers state legal duties.

**Read this first.** This topic organizes existing library source notes, preserving their reading, edition and attribution limits. It does not newly verify the underlying records.

## Overview

- **EPRI's 2019 studies combine laboratory tests with modeled terminal disruption.** The modeled 5%/15% line-terminal results and free-field relay tests have different populations and exposure routes. [EPRI 2019 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EPRI%202019%20-%20HEMP%20and%20the%20Bulk%20Power%20System.md)
- **The 2020 pilot portfolio was partly in design.** Fourteen of 19 sites had completed assessment and entered mitigation design; one CenterPoint project was reported in service. [EPRI 2020 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EPRI%202020%20-%20HEMP%20Hardening%20Pilot%20Projects%20Status.md)
- **Federal plans and waveform guidance are narrower than installed grid hardening.** DOE's action plan is not a budget document and its 2021 waveforms are not hardening standards. [DOE plan f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DOE%20Electromagnetic%20Pulse%20Resilience%20Action%20Plan%202017.md) [DOE waveforms f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DOE%20HEMP%20Waveform%20Benchmarks%20Memorandum%202021.md)

## Facts

### Federal policy outputs and program status

- DHS's 2018 strategy traces its authority to the 2016 mandate and states a 2018–2026 horizon with biennial updates. [DHS strategy f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DHS%20EMP%20and%20GMD%20strategy%20-%20October%202018.md)
- DHS's August 2020 status report says its initial quadrennial risk assessment was still in development and separately reports built EMP-hardened FEMA communications facilities. These are different program outputs. [DHS status f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DHS%20Electromagnetic%20Pulse%20Program%20Status%20Report%202020.md)
- DOE's January 2017 action plan is not a budget document and says detailed prior testing focused on military communications/weapons rather than high-voltage systems. [DOE plan f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DOE%20Electromagnetic%20Pulse%20Resilience%20Action%20Plan%202017.md)
- The March 2019 executive order directs early-stage R&D and pilots; signing and Federal Register publication occurred on different dates. [EO 13865 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Executive%20Order%2013865%20-%20Coordinating%20National%20Resilience%20to%20EMP%202019.md)
- DOE's January 2021 waveform guidance fulfils an executive-order output but expressly says its waveforms are not hardening standards or infrastructure risk estimates. [DOE waveforms f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DOE%20HEMP%20Waveform%20Benchmarks%20Memorandum%202021.md)
- DOE's undated CESER page describes funded EMP/GMD pilots at two power plants, four substations, a distribution project and a gas pipeline project, without named completion dates. [CESER portfolio f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DOE%20CESER%20Electromagnetic%20Pulse%20Activities%20-%20Pilot%20Status%20Page.md)
- CRS's December 2022 report describes US EMP-hardened-equipment adoption as market-driven and says multiple federal deadlines had passed; it is a dated assessment, not a 2026 status audit. [CRS 2022 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Ensuring%20Electricity%20Infrastructure%20Resilience%20Against%20Electromagnetic%20Threats%20-%20CRS%202022.md)

### Susceptibility tests and modeled screening

- Savage and colleagues' January 2010 E1 synthesis identifies cable/wiring coupling as the main electronic pathway and lists five grid concern categories; these are assessed vulnerabilities. [E1 report f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Meta-R-320%20-%20Early-Time%20E1%20HEMP%20and%20the%20US%20Power%20Grid.md)
- Gilbert and colleagues' 2010 E3 New York scenario flags 100 transformers using a 200 A/phase possible-failure screen; it does not demonstrate 100 failures and qualifies breaker-risk estimates. [E3 report f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Meta-R-321%20-%20Late-Time%20E3%20HEMP%20and%20the%20US%20Power%20Grid.md)
- EPRI's 2019 model estimates disrupted/damaged relays at approximately 5% and 15% of line terminals for 25/50 kV/m maxima. Its separate free-field tests report no permanent-damage responses, with some disruption at 15 kV/m. [EPRI 2019 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EPRI%202019%20-%20HEMP%20and%20the%20Bulk%20Power%20System.md)
- EPRI's 2022 E3 study uses eleven locations and 89 transformer thermal models. Its environment-specific counts flag potential thermal risk, without observed transformer failures. [EPRI thermal assessment f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EPRI%202022%20-%20Updated%20E3%20HEMP%20Transformer%20Thermal%20Assessment.md)

- The EMP Commission's 2017 E3 reconstruction uses two 1962 Soviet tests and assumes uniform 1 mS/m ground conductivity; its calculated 85 V/km southern-CONUS value is scaled rather than measured in the United States, and is expressly not an absolute worst case. [EMP Commission 2017 f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Recommended%20E3%20HEMP%20Heave%20Electric%20Field%20Waveform%202017.md)

### Pilot installations and cost boundaries

- EPRI's November 2020 portfolio counts 19 substations: 14 had reached mitigation design after assessment and one CenterPoint pilot was reported in service. [EPRI pilots f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EPRI%202020%20-%20HEMP%20Hardening%20Pilot%20Projects%20Status.md)
- EPRI's July 2021 distribution research offer prices participation at $70,000 or $30,000 by annual throughput and proposes a 24-month schedule. These are research fees and a plan. [EPRI distribution project f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EPRI%202021%20-%20HEMP%20Distribution%20Systems%20Research%20Notice.md)
- The 2008 EMP Commission report estimates selected transformer-associated protection at $250–500 million in 2007 dollars, with overhead and normal renewal assumptions; it is not transformer replacement expenditure or a comprehensive installed-program bill. [EMP Commission 2008 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EMP%20Commission%20Critical%20National%20Infrastructures%202008.md)
- The December 2019 digital-substation account describes a one-transformer/four-feeder backup constructed/deployed in four weeks, normally collecting data without tripping until conventional protection is compromised. [Smit et al. f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EMP%20Digital%20Substation%20-%20CenterPoint%202019.md)
- JBSA's participant account reports an April 2020 $5 million state award, $3.4 million cash match and $600,000 in kind. Commitments and attributed local construction effects do not constitute an expenditure audit. [JBSA funding account f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/JBSA%20San%20Antonio%20Grid%20Protection%20Funding%20and%20EMP%20Plans%202021.md)

- EPRI reports Duke selected a greenfield site in spring 2019 and completed a two-transformer 115/24 kV E1-hardened substation in spring 2022; this is a dated completion claim. [EPRI Duke account f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EPRI%202022%20-%20Duke%20Energy%20E1%20HEMP%20Substation%20Completion.md)

- Baker's 2017 EMP/solar-storm report gives a $1–10 billion estimate for protecting US transmission transformers, without an inventory, unit-cost derivation, dollar base year or lifecycle scope; it is not measured installed spending. [Baker 2017 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Risk-Based%20National%20Infrastructure%20Protection%20Priorities%20for%20EMP%20and%20Solar%20Storms.md)

## Views

- The Foundation for Resilient Societies' June 2013 signers urge executive implementation of selected EMP Commission findings while expressly declining endorsement of H.R. 2417 or any particular bill. [FRS letter f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/FRS%20and%20EMP%20Commission%20members%20-%20Obama%20letter%20June%202013.md)

- EMP Commission chair Graham prioritizes hard-to-replace assets, reactors and spent-fuel facilities and asserts affordable military-method adaptation, without an itemized national budget in this report. [Graham 2017 v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EMP%20Commission%20Chairman%20Report%202017%20amended%202018.md)

- In 2015 testimony, Woolsey urged passage of SHIELD or GRID legislation and attributed earlier stalling to utility lobbying. This is his advocacy and causal allegation, with no independently established lobbying effect or primary documentation of the unnamed senator's alleged hold. [Woolsey 2015 f2, v1–v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Woolsey%20on%20SHIELD%20and%20GRID%20-%20Senate%20testimony%20July%202015.md)

## Contradictions

The evidence retains its separate populations, endpoints and source status; no pooled estimate is supplied.

## Key numbers

Numbers remain attached to their source, date and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

- No complete independently audited grid-hardening inventory, matched outage-risk reduction estimate or common installed-cost model follows from these portfolio reports.
- Research fees, grants, modeled susceptibility, construction claims and in-service protection retain separate meanings.

## Sources
- [Electromagnetic Pulse (EMP) Program Status Report](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DHS%20Electromagnetic%20Pulse%20Program%20Status%20Report%202020.md) · tier 1 · report · 2020
- [DOE Electromagnetic Pulse Resilience Action Plan](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DOE%20Electromagnetic%20Pulse%20Resilience%20Action%20Plan%202017.md) · tier 1 · report · 2017
- [Physical Characteristics of HEMP Waveform Benchmarks for Use in Assessing Susceptibilities of the Power Grid, Electrical Infrastructures, and Other Critical Infrastructure to HEMP Insults](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DOE%20HEMP%20Waveform%20Benchmarks%20Memorandum%202021.md) · tier 1 · report · 2021
- [Report of the Commission to Assess the Threat to the United States from Electromagnetic Pulse (EMP) Attack: Critical National Infrastructures](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EMP%20Commission%20Critical%20National%20Infrastructures%202008.md) · tier 1 · report · 2008
- [High-Altitude Electromagnetic Pulse and the Bulk Power System: Potential Impacts and Mitigation Strategies](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EPRI%202019%20-%20HEMP%20and%20the%20Bulk%20Power%20System.md) · tier 1 · report · 2019
- [Coordinating National Resilience to Electromagnetic Pulses](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Executive%20Order%2013865%20-%20Coordinating%20National%20Resilience%20to%20EMP%202019.md) · tier 1 · legislation · 2019
- [Recommended E3 HEMP Heave Electric Field Waveform for the Critical Infrastructures](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Recommended%20E3%20HEMP%20Heave%20Electric%20Field%20Waveform%202017.md) · tier 1 · report · 2017
- [Strategy for Protecting and Preparing the Homeland Against Threats of Electromagnetic Pulse and Geomagnetic Disturbances](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DHS%20EMP%20and%20GMD%20strategy%20-%20October%202018.md) · tier 2 · report · 2018
- [CESER Electromagnetic Pulse (EMP) Activities](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DOE%20CESER%20Electromagnetic%20Pulse%20Activities%20-%20Pilot%20Status%20Page.md) · tier 3 · webpage
- [Chairman’s Report](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EMP%20Commission%20Chairman%20Report%202017%20amended%202018.md) · tier 3 · report · 2017
- [EMP Digital Substation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EMP%20Digital%20Substation%20-%20CenterPoint%202019.md) · tier 2 · article · 2019
- [Ensuring Electricity Infrastructure Resilience Against Deliberate Electromagnetic Threats](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Ensuring%20Electricity%20Infrastructure%20Resilience%20Against%20Electromagnetic%20Threats%20-%20CRS%202022.md) · tier 2 · report · 2022
- [High-Altitude Electromagnetic Pulse Hardening Pilot Projects: Status and Future Research](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EPRI%202020%20-%20HEMP%20Hardening%20Pilot%20Projects%20Status.md) · tier 2 · report · 2020
- [Assessment and Mitigation of High-Altitude Electromagnetic Pulse Impacts on Distribution Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EPRI%202021%20-%20HEMP%20Distribution%20Systems%20Research%20Notice.md) · tier 3 · report · 2021
- [EPRI Research Helps Mitigate E1 HEMP as a National Security Risk to the Bulk Electric System](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EPRI%202022%20-%20Duke%20Energy%20E1%20HEMP%20Substation%20Completion.md) · tier 2 · report · 2022
- [Updated Late-Time High-Altitude Electromagnetic Pulse (E3 HEMP) Transformer Thermal Assessment](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EPRI%202022%20-%20Updated%20E3%20HEMP%20Transformer%20Thermal%20Assessment.md) · tier 2 · report · 2022
- [Government Emergency Actions on Electromagnetic Pulse Threats: Letter to President Barack Obama with appendices](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/FRS%20and%20EMP%20Commission%20members%20-%20Obama%20letter%20June%202013.md) · tier 2 · report · 2013
- [Power grid protection at forefront of San Antonio, JBSA electromagnetic defense initiatives](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/JBSA%20San%20Antonio%20Grid%20Protection%20Funding%20and%20EMP%20Plans%202021.md) · tier 2 · article · 2021
- [The Early-Time (E1) High-Altitude Electromagnetic Pulse (HEMP) and Its Impact on the U.S. Power Grid](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Meta-R-320%20-%20Early-Time%20E1%20HEMP%20and%20the%20US%20Power%20Grid.md) · tier 2 · report · 2010
- [The Late-Time (E3) High-Altitude Electromagnetic Pulse (HEMP) and Its Impact on the U.S. Power Grid](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Meta-R-321%20-%20Late-Time%20E3%20HEMP%20and%20the%20US%20Power%20Grid.md) · tier 2 · report · 2010
- [Risk-Based National Infrastructure Protection Priorities for EMP and Solar Storms](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Risk-Based%20National%20Infrastructure%20Protection%20Priorities%20for%20EMP%20and%20Solar%20Storms.md) · tier 2 · report · 2017
- [Heading Toward An EMP Catastrophe](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Woolsey%20on%20SHIELD%20and%20GRID%20-%20Senate%20testimony%20July%202015.md) · tier 2 · testimony · 2015
