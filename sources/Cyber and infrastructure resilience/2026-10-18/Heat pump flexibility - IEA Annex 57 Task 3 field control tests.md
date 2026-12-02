---
type: "source"
kind: "report"
title: "IEA Heat Pumping Technologies Annex 57 - Task 3 report: Concepts for heat pump flexibility and promising solutions"
author: ["Mascherbauer, Philipp","Ortmann, Philipp","Oliva, Axel","Schmidt, Dietrich","Bakker, Marion","Lindahl, Markus","Pedersen, Svend Vinther","Meesenburg, Wiebke"]
issued: "2024-01"
publisher: "IEA Heat Pumping Technologies TCP"
link: "https://heatpumpingtechnologies.org/content/uploads/sites/69/2024/03/task-3reportdtifinal.pdf"
tier: 1
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# IEA Heat Pumping Technologies Annex 57 - Task 3 report: Concepts for heat pump flexibility and promising solutions

**Provenance.** Read title/contents and §2.5, pp.19-22, reporting RISE's Swedish SLAV field tests. This section repeats [SLAV's original final report](https://www.ri.se/sites/default/files/2024-05/SLAV%20final%20report%20230621.pdf), whose related security assessment is separately noted. The two accounts are one set of field tests, not independent replications.

**Who is behind it.** Heat-pump/energy researchers and agencies at TU Wien, AIT, Fraunhofer ISE/IEE, RVO, RISE, DTI and DTU. The programme develops useful heat-pump flexibility; these were authorized control experiments, not penetration tests. Device manufacturer cooperation constrains generalization.

## Facts

- The field tests used "three inverter-controlled ground source heat pumps", in three Swedish homes, controlled from Stockholm through one manufacturer's cloud/API (§2.5, p.19). The devices were unmodified; APIs lacked direct compressor on/off/rate controls, so researchers used an indirect strategy. Original SLAV results repeated January 2024. ^f1
- An already running unit's power "increased around 50 %" over about fifteen minutes (§2.5.1, p.20). This is a slow relative increase, not a measured synchronous MW step or fleet/grid-base result. SLAV field result repeated January 2024. ^f2
- Heat pumps "stopped within 5-8 seconds" when compressor frequency was low; stopping took longer at higher compressor frequency (§§2.5.2/2.5.6, pp.21-22). SLAV field result repeated January 2024; not an unconditional bound for every state. ^f3
- During domestic hot-water production, the "stop signal will be ignored" under the tested strategy (§2.5.6, p.22). Auxiliary-heater sub-second operation was not demonstrated (§2.5.5). SLAV field result repeated January 2024. ^f4

## Views

- The authors argue flexibility services need better demand-response commands and knowledge of device operating state. The evidence supports asymmetric, state-dependent control, rather than arbitrary rapid changes in either direction (§2.5). ^v1

## Summary

The report supplies concrete evidence for cloud-mediated heat-pump control and its physical limits. Three installed devices were reachable through a manufacturer's service, but the control functions did not directly expose all compressor and auxiliary-heater actions. Researchers devised a strategy using existing API functions.

Interruption could be quick under some conditions, while increasing running load took minutes and restart behaviour reflected internal heat-management logic. Hot-water mode could override the attempted interruption. Such constraints matter when converting reachable device counts into an attack's usable load and rate of change. A large installed fleet cannot automatically be treated as a switch capable of producing its rated MW instantly.

The study does not show a vulnerability, malicious access, unauthorized fan-out or national-grid effects. Its relevance is empirical characterization of the authorized electrical-control path. The original SLAV security assessment must be kept separate from generic cyber-risk warnings.

## Key numbers

Three installed heat pumps; approximately 50% increase over fifteen minutes; five-to-eight-second stopping in the stated condition: f1-f3. No aggregate MW or grid-load base is provided for these experiments.

## Methods and limits

One manufacturer, three homes, indirect API control and selected operating modes. Figure power values were not used to infer an aggregate fleet result. No compromised fleet or grid consequence demonstration.
