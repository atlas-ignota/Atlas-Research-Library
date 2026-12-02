---
type: "source"
kind: "article"
title: "Enhancing Synchrophasor Reliability Through Network-Based Time Synchronization: KEPCO’s Practical Approach"
author: ["Kim, Chunghyo","Kim, Hanbyul","Lee, Sangyoum","Noh, Juhwan","Ghahremani, Esmaeil","Kim, Yongdae"]
issued: "2025-01"
publisher: "IEEE Power and Energy Magazine"
link: "http://dx.doi.org/10.1109/MPE.2024.3430888"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
retracted: false
doi: "10.1109/mpe.2024.3430888"
status: "unreviewed"
standing: "noncanonical"
---

# Enhancing Synchrophasor Reliability Through Network-Based Time Synchronization: KEPCO’s Practical Approach

**Provenance.** Read the [author-hosted article](https://syssec.kaist.ac.kr/pub/2025/KEPCO_Chunghyo.pdf), especially the Korean synchronization events, master-clock implementation and distribution trial. Bibliography helper confirms January/February 2025 issue.

**Who is behind it.** Three KEPCO engineers, two KAIST researchers and a Hydro-Québec researcher. Utility implementation reporting with a favorable assessment of its own design, not an independent robustness audit.

**Full-text restriction.** The copy states "Authorized licensed use limited to" KAIST and "Restrictions apply." No full text made.

## Facts

- Conventional SCADA had "not reported any direct impact" from the North Korean jamming discussed (p.83). As of the 2025 account; authors' reporting, not evidence of a Korean grid-jamming outage. ^f1
- KEPCO analyzed ten days in August 2023 and found "12 PMUs" with recurring synchronization loss associated with satellite-shadow valleys (p.83). As of that analysis; original operational data, with terrain attribution argued from the pattern. ^f2
- The described master-clock system has "two sets of devices", KRISS fiber time and GPS as fallback/long-term comparison; regional distribution uses utility fiber/PTP with GPS backup (pp.85–88). As of the 2025 article; original implementation description, not proof of completed fleet-wide rollout. ^f3
- Two substation trials stayed within "300 nanoseconds" of GPS over 17-hour measurements in November 2022 (pp.88–89). Original time-transfer results, not 17-hour GNSS-loss/holdover tests. ^f4

## Views

- KEPCO's authors favor network timing as primary and satellite time as backup, while planning further PTP upgrades and dedicated timing networks (p.89). Their deployment plan is prospective and preserves dependence on functioning communication paths. ^v1

## Summary

This source supplies concrete equipment and network detail beyond a generic recommendation to install backup clocks. KEPCO describes a redundant atomic master-clock system conditioned against Korea Standard Time delivered over fiber, with GPS comparisons and fallback. Time is distributed through regional centers and substations over existing optical infrastructure.

The operational motivation includes both geopolitical jamming and terrain. The documented recurring PMU events concern satellite obstruction, not a proven North Korean jamming effect on grid control. The PMUs described were research deployments, with broader operational integration and expansion planned.

The measured results show accurate time transfer to two remote substations and months of accurate master-clock comparison. They do not establish how long end devices stay within tolerance after loss of both fiber and satellites, or whether every substation has the described redundancy. The paper explicitly retains GPS as a fallback if the network is unavailable.

## Key numbers

- 12 PMUs with recurring events in the August 21–30, 2023 analysis (p.83).
- Two 17-hour distribution measurements in November 2022; within 300 ns of GPS (p.89).

## Methods and limits

Utility logs and clock-comparison demonstrations, not adversarial testing or installed-coverage audit. Future expansion and architecture diagrams are not completion evidence.
