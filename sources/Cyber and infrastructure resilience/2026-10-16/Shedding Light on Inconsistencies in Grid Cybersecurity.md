---
type: "source"
accessed: "2026-10-16"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI cyber risk assessments for critical infrastructure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Shedding Light on Inconsistencies in Grid Cybersecurity: Disconnects and Recommendations"
author: ["Singer, Brian","Pandey, Amritanshu","Li, Shimiao","Bauer, Lujo","Miller, Craig","Pileggi, Lawrence","Sekar, Vyas"]
issued: "2023-05"
publisher: "2023 IEEE Symposium on Security and Privacy (SP)"
doi: "10.1109/sp46215.2023.10179343"
link: "http://dx.doi.org/10.1109/SP46215.2023.10179343"
license: "https://doi.org/10.15223/policy-009"
---

# Shedding Light on Inconsistencies in Grid Cybersecurity: Disconnects and Recommendations

**Provenance.** Read [author manuscript](https://users.ece.cmu.edu/~lbauer/papers/2023/sp23-grid.pdf), especially §§3–7; GovAI citation. DOI helper matched title/authors. Its licence field is an IEEE policy link, not an established open-republication grant.

**Who is behind it.** Carnegie Mellon security/power researchers; C3.ai, Microsoft, Army and DARPA support disclosed.

## Facts
- Expert survey had “18 participants”; distributed May–August 2021 (§3; original study as published 2023). ^f1
- Implements “steady-state simulations rather than dynamic models” (§6; 2023; original methods). ^f2

## Views
- Authors find attacker assumptions, grid topology, emergency conditions and missing/misrepresented controls can alter feasibility in either direction (§5). ^v1

## Summary
Four threat families include load manipulation, false telemetry, substation disconnection and generation takeover. Access is assumed, not demonstrated; AI uplift is unmeasured. More realistic topologies weaken some demand attacks while stressed conditions strengthen substation attacks.

## Key numbers
- 18 experts (§3); four illustrative operating scenarios (§§5–6). No AI threshold or catastrophic-loss probability.

## Methods and limits
Simulates power flow, reserves and state estimation on public synthetic grids. No dynamic cascade/recovery model or week-long harm estimate; protective-control modeling is not evidence of software-independent protection.

## 2026-10-18 - codex-2 - gpt-6

**Provenance.** Reread the same work's [author PDF](https://www.brianhacks.com/papers/sp23-grid.pdf), particularly §§5.2 and 6, physical PDF pp.10/12. This addition addresses load-attack modeling; existing topics and metadata remain unchanged. No new full text made in this pass.

### Facts

- The original synthetic Polish case has "21 lines exceeding their capacity ratings" before an attack (§5.2, PDF p.10); the authors validate that power-flow finding in PowerWorld. Original model audit, published 2023. This concerns an input dataset, not an observed defect in the operating Polish grid. ^f-c2-20261018-1
- To repair public cases, the authors raise selected line ratings until N-1 checks pass and add reserves; the attack experiment then assumes "operators have 10-minute generation reserve capabilities" (§5.2, PDF p.10). Original steady-state study, 2023; it addresses a different time horizon from a sub-second frequency nadir. ^f-c2-20261018-2
- The paper says BlackIoT "did not simulate realistic power limits" or responsive reserve generation (§6, PDF p.12). Its own incremental model comparison finds that unlimited droop overstates safety, whereas omitting deployable reserves overstates attack impact. Original modeling comparison, 2023; this does not establish arbitrary real-grid dynamic ride-through. ^f-c2-20261018-3

### Views

- Singer and colleagues argue that realistic topology and the full set of relevant controls are prerequisites for meaningful MadIoT consequence estimates (§§5-7). Their repairs are illustrative model changes, not an operator-approved validation of those synthetic networks. Their threshold comparison gives percentage changes without an accompanying total-MW base in that passage; no absolute MW is inferred here. ^v-c2-20261018-1
