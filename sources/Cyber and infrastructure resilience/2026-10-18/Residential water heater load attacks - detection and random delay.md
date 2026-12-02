---
type: "source"
kind: "paper"
title: "Detection of Load-Altering Cyberattacks Targeting Peak Shaving Using Residential Electric Water Heaters"
author: ["Youssef, El-Nasser S.","Labeau, Fabrice","Kassouf, Marthe"]
issued: "2022-10-21"
publisher: "Energies"
doi: "10.3390/en15207807"
link: "https://doi.org/10.3390/en15207807"
license: "CC BY 4.0"
tier: 2
bib: "verified"
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Detection of Load-Altering Cyberattacks Targeting Peak Shaving Using Residential Electric Water Heaters

**Provenance.** Read the published PDF's attack model, mitigation, dataset construction and limitations (§§3-6 and 7.2). Found through household-load searches; DOI helper matched. [Publisher source](https://www.mdpi.com/1996-1073/15/20/7807). This note evaluates the fleet model and control constraints, not the detector's full score table.

**Who is behind it.** McGill and Hydro-Québec researchers. Original residential-load/detection simulation with practical utility interest; authors evaluate their own detector and proposed mitigation.

## Facts

- Each simulated daily profile aggregates "1000 individual EWHs’ proﬁles" at one-minute resolution (§6.2, p.10). Attacks restore set points during peak shaving; platform compromise is assumed. Original simulation, October 2022; no installed thousand-device takeover is performed. ^f1
- Proposed protection uses a "hardwired, random, activation delay circuit" in each water-heater controller (§5, p.9), with a fifteen-minute delay window in evaluated mitigated datasets (§6.2.4). Original proposal/simulation, 2022, not deployed hardware validation. ^f2
- The authors say exact consequences require "detailed modeling of the power system under study" (§3.1, p.6). Their bulk-grid blackout discussion extrapolates BlackIoT, rather than adding a grid-dynamics model of the simulated household fleet. Original methodological caveat, 2022. ^f3

## Views

- The authors argue independent random delay buys detection and response time by spreading restored-load demand. Their detector simulations support this under the chosen attack/data model, while message telemetry and appliance-level data availability are practical constraints (§§4.4/7.2). ^v1

## Summary

The study models a service that has deliberately interrupted household water heating to shave peaks. Restoring many set points at once can synchronize the resulting rebound. It compares detection with and without local randomized activation, and includes weaker attacks affecting subsets of heaters.

Its contribution is appliance-load/detection behaviour, not a new validated national-grid failure threshold. One-minute telemetry, synthetic hot-water profiles and assumed access shape the results. The paper explicitly requires detailed grid models before turning its simulated demand surge into equipment-damage or blackout claims. It reports no concurrent fleet MW change against a specified operating-grid load base.

## Key numbers

1,000 simulated heaters; one-minute profiles; fifteen-minute mitigation window: f1-f2. No national-grid MW denominator is provided for this household model.

## Methods and limits

Simulated hot-water demand adapted to Québec, MATLAB detector training/testing, assumed malicious commands; no fleet exploit, independent hardware delay test or coupled grid-frequency simulation. No table scores are reproduced without cell verification.
