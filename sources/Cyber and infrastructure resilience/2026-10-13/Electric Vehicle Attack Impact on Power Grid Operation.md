---
type: source
kind: paper
title: "Electric vehicle attack impact on power grid operation"
author: ["Sayed, Mohammad Ali", "Atallah, Ribal", "Assi, Chadi", "Debbabi, Mourad"]
issued: 2022-05
publisher: "International Journal of Electrical Power & Energy Systems"
link: "http://dx.doi.org/10.1016/j.ijepes.2021.107784"
doi: "10.1016/j.ijepes.2021.107784"
arxiv: "2111.11317"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-vehicle charging attacks, grid models and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
csl-type: journal-article
oa-url: "https://arxiv.org/pdf/2111.11317"
oa-version: "submittedVersion"
bib-checked: 2026-10-13
---

# Electric Vehicle Attack Impact on Power Grid Operation

**Provenance.** Read [arXiv v1 PDF](https://arxiv.org/pdf/2111.11317), §§3.5, 4.2 and 4.6. arXiv identifies the 2022 journal version and DOI; the preprint was submitted 2021-11-22. Bibliographic verification awaits bib.

**Who is behind it.** Concordia security researchers and Hydro-Québec Research Institute's Atallah. Original modeled effects plus a vulnerability review, not an observed EV botnet.

## Facts

- The EV attack model assumes "pf=0.6 lagging" (§3.5, preprint p.10; repeated §4.2, p.14). Original modeling assumption, 2021. ^f1
- The 7-bus comparison reports "30 MW (50MVA)" destabilization versus recovery from 48 MW/60 MVA of residential load (§4.6.4, p.24). Original simulation, 2021; the differing reactive-power assumptions are central. ^f2
- Simulations use the "WSCC 9-bus system" and a textbook 7-bus case (§4.2, p.14). Original setup, 2021. ^f3

## Views

- Sayed and colleagues argue that converter-load characteristics and potential bidirectional control make EV charging especially consequential. Their numerical support depends on the assumed power factor and control model; no prevalence estimate for that authority in deployed chargers. ^v1

## Summary

The useful addition to household-appliance studies is reactive power: the same active-power change need not produce the same voltage effect. The authors compare ordinary residential demand with a lower-power-factor EV load and examine charging, discharging and repeated changes.

The headline should remain attached to f1–f3. Thirty megawatts is a threshold in this small model and selected scenario, not a measured capability to black out an interconnection. The analysis does not demonstrate that compromising an application lets an adversary override real charger power-factor controls or battery protections.

The source's language about grid damage describes simulated instability and inferred consequences. No turbine, inverter or transformer was physically damaged in the experiment read here. Its reported EV counts also deserve an arithmetic check: §4.6.2 pairs 6,000 vehicles at 7.2 kW with 48 MW, whereas direct multiplication gives 43.2 MW. For comparison use modeled MW/MVA, not those counts.

Read with [[Cybersecurity for Electric Vehicle Charging Infrastructure - SAND2022-9315]], which studies a much larger grid and reaches less severe bulk-system results under different assumptions.

## Key numbers

- 30 MW / 50 MVA versus 48 MW / 60 MVA: f2.
- EV power factor 0.6; two small test systems: f1, f3.

## Methods and limits

PowerWorld simulation and secondary vulnerability review; assumed prior compromise, simultaneous operation and EV load properties. No fleet-scale penetration test or validated permanent-damage endpoint.
