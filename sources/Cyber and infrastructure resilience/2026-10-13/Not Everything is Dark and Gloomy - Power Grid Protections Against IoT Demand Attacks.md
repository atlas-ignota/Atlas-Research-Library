---
type: source
kind: paper
title: "Not Everything is Dark and Gloomy: Power Grid Protections Against IoT Demand Attacks"
author: ["Huang, Bing","Cardenas, Alvaro A.","Baldick, Ross"]
issued: 2019
publisher: "USENIX Association; 28th USENIX Security Symposium, pp. 1115–1132"
link: "https://www.usenix.org/conference/usenixsecurity19/presentation/huang"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Not Everything is Dark and Gloomy: Power Grid Protections Against IoT Demand Attacks

**Provenance.** Read [USENIX proceedings PDF](https://www.usenix.org/system/files/sec19-huang.pdf), particularly §§4–5 and the assumptions in §5.1. Bibliography from USENIX.

**Who is behind it.** UT Austin power-system researchers and a UC Santa Cruz security researcher. Original simulation study that directly contests BlackIoT's impact estimates; operational expertise strengthens model criticism, not a claim of universal immunity.

## Facts

- The regional model has more than 5,000 buses. A 1% increase is 822.7 MW; the simulation reports "no transmission line is overloaded" by the attack (§5.2.1, printed pp.1124–1125). Original simulation, 2019. ^f1
- A 10% increase is 8,227.3 MW, equivalent to over eight million assumed 1 kW air conditioners; protection stabilizes it by "shedding 5% of the system load" (§5.2.2, pp.1125–1126). Original simulation, 2019; load shedding itself interrupts service. ^f2
- The assumed compromised load is "evenly distributed" (§5.1, p.1124). Simultaneous, unlimited attacker control is also assumed. Original threat-model specification, 2019. ^f3

## Views

- Huang, Cardenas and Baldick judge widespread bulk-grid blackout difficult in the tested scenarios because governors, time-delayed trips and controlled shedding intervene. They recognize islanding and service loss; their conclusion is scoped to the model and attacks studied. ^v1

## Summary

This is the essential counterweight to [[BlackIoT - IoT Botnet of High Wattage Devices Can Disrupt the Power Grid]]. It combines transient and steady-state simulations and represents protection activation across time. Electrical overload is not treated as an immediate, unmitigated cascade. Under-frequency shedding can preserve generation and stability while sacrificing some customers.

Surviving bulk-grid operation and uninterrupted customer service are different endpoints. The result supports testing existing protections before funding an entirely new backstop. It also warns against presenting every coordination capability as a sufficient blackout capability.

Its reassuring finding is conditional, too. Uniformly spread load changes need not stress the same locations as a geographically selective attack. [[MaDIoT 2.0 - Modern High-Wattage IoT Botnet Attacks and Defenses]] changes that assumption and models a wider set of controls and protections. The disagreement should remain visible in strategy notes rather than being resolved by choosing the most alarming or most comforting headline. No study here measures a present hostile household fleet or proves an arbitrary low-inertia future grid would survive.

## Key numbers

- 1% = 822.7 MW; 10% = 8,227.3 MW: f1–f2.
- 5% load shed in the 10% scenario: f2, not zero customer impact.

## Methods and limits

Simulation of an actual regional model plus a small benchmark, with modeled protection settings. The one-percent comparison is not a same-grid replication of the Polish result. No field attack or permanent equipment-damage endpoint.
