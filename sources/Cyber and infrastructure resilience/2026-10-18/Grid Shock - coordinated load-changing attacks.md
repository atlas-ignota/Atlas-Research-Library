---
type: "source"
kind: "paper"
title: "Grid Shock"
author: ["Dabrowski, Adrian","Ullrich, Johanna","Weippl, Edgar R."]
issued: "2017-12-04"
publisher: "Proceedings of the 33rd Annual Computer Security Applications Conference"
doi: "10.1145/3134600.3134639"
link: "https://doi.org/10.1145/3134600.3134639"
tier: 2
bib: "verified"
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Grid Shock

**Provenance.** Read the [author preprint](https://ics.uci.edu/~dabrowsa/dabrowski-acsac17-gridshock-preprint.pdf), especially §§3, 5 and limitations. Full document title: Grid Shock: Coordinated Load-Changing Attacks on Power Grids: The Non-Smart Power Grid is Vulnerable to Cyber Attacks as Well. DOI helper's abbreviated title identifies the same work. No full text: p.1 says "to post on servers or to redistribute to lists, requires prior specific permission and/or a fee."

**Who is behind it.** SBA Research Vienna security researchers; Austrian FFG CyPhySec/COMET support. Original device measurements and simplified grid simulation; assumed botnet acquisition and synchronization.

## Facts

- At a ten-second start-time parameter, simulated static load-shedding thresholds are "6,000 MW", "7,500 MW" and "10,500 MW", respectively against 2016 reference load levels 263,591 / 409,823 / 583,711 MW (§5, pp.7-8). These are about 2.28% / 1.83% / 1.80% (analyst calculations). Original 2017 model; network loads are repeated from ENTSO-E statistics rather than independently measured here. ^f1
- Device measurements cover computer/peripheral demand; thermostats enter assumed device mixes (Tables 3/5 and §§4-5). The quoted subtitle "Non-Smart" identifies its concern with ordinary internet-connected equipment as well as future IoT. Original mixed measurement/model study, 2017; no compromised fleet or operating-grid attack. ^f2

## Views

- Dabrowski and colleagues argue correlated demand can defeat the assumption that individual consumer changes average out. Their lower-inertia and feedback scenarios can need less load than the static cases, but outcomes depend on grid operating assumptions. ^v1

## Summary

The paper precedes BlackIoT and studies step, repeated and inter-zone demand manipulation. It links measured device power differences to hypothetical botnet compositions, then estimates grid-frequency consequences. The static results have explicit system-load denominators and must not be transferred unchanged to other grids.

Its simplified MATLAB/Simulink model includes primary response and load self-regulation; it omits the wider cascade and operational complexity of a real interconnection. Large botnet counts are feasibility estimates, not an observed fleet. Later protection, topology and reserve critiques in the library remain relevant when citing its electrical consequences.

## Key numbers

Static modeled steps 6,000 / 7,500 / 10,500 MW with respective load bases in f1. No fleet-scale measured MW change.

## Methods and limits

Device power measurements plus simplified system-frequency model; assumed control at scale. Numerical values taken from narrative rather than flattened tables. No independently tested reserve/protection settings or restoration estimate.
