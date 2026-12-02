---
type: "source"
kind: "paper"
title: "Remote Control of Smart Meters: Friend or Foe?"
author: ["Costache, Mihai","Tudor, Valentin","Almgren, Magnus","Papatriantafilou, Marina","Saunders, Christopher"]
issued: "2011-09"
publisher: "2011 Seventh European Conference on Computer Network Defense"
link: "https://doi.org/10.1109/EC2ND.2011.14"
doi: "10.1109/ec2nd.2011.14"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Smart-meter remote switching, attack exposure and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Remote Control of Smart Meters: Friend or Foe?

**Provenance.** Read the complete eight-page [SysSec project manuscript](https://www.syssec-project.eu/m/page-media/3/costache-ec2nd11.pdf); found by following Anderson and Fuloria forward. DOI helper confirms the work and lists a submitted-version Zenodo record (3430747), which returned HTTP 410 in this run. Keep all versions in this note.

**Who is behind it.** Chalmers researchers span computer security and electrical engineering. Acknowledged support: Swedish Civil Contingencies Agency and EU FP7 grant 257007. They argue for joint security/electrical analysis; this is academic scenario modelling, with no identified real utility deployment or incident.

## Facts

- Their implemented PowerWorld example represents six customer buildings with “10 to 50kW” individual instantaneous loads and three local generation facilities (§IV.A, manuscript p.5). As of 2011; original model setup, unusually large for ordinary households and not a national grid. ^f1
- Switching two modelled customer loads off produces voltage “peaks of +17%” at the remaining target bus (§IV.C, manuscript p.6). As of 2011; original simulation result. Physical appliance damage was inferred, not experimentally measured. ^f2
- The wide-area frequency case is “presented from a theoretical view” (Conclusion, manuscript p.7). As of 2011; original description of the study's scope: the paper does **not** numerically simulate a national mass disconnect/reconnect. ^f3

## Views

- The authors assess that synchronized shedding followed by reconnection could destabilize frequency, conditional on controllable load, grid topology, system stress and generator response (§III.B). Their reasoning compares abrupt load changes with available reserve and response capabilities; no general success probability or meter threshold is estimated. ^v1
- They recommend considering both hardened meters and electrical mitigations such as voltage regulation (§IV–VI). The claimed damage from the simulated overvoltage assumes absent voltage regulators; it is an assessment rather than demonstrated equipment destruction. ^v2

## Summary

Costache and colleagues separate two consequences of remote meter control. The first is a geographically broad frequency-disturbance scenario: an attacker sheds a large controlled load and reconnects it after operators reduce generation. They explain why outcome depends on load at the attack time, generation mix and grid structure, but do not run a bulk-system dynamic simulation of this scenario.

The second, actually simulated case is a small distribution neighborhood with six loads and three renewable generators. PowerWorld computes the voltage at an unaffected customer while selected other customers are disconnected. One switched load produces a short, limited excursion; switching two produces the reported 17% overvoltage. The relevant resource is controlled power and its location, rather than the fraction of meters alone.

## Key numbers

- Six customer buildings; 10–50 kW instantaneous loads; three local generation facilities (§IV.A).
- Reported target-bus overvoltage peak: +17% in the two-meter scenario (§IV.C). This is a simulated voltage magnitude, not lost national load or measured damage.

## Methods and limits

- Static/time-profile power-flow model of a specific neighborhood; 24 simulation seconds represent a day (§IV.A). This time compression does not measure real switching speed.
- Assumes meter control and shared encryption knowledge; does not demonstrate exploitation. Load profiles and configuration change the result. No US remote-disconnect inventory or head-end command capacity.
