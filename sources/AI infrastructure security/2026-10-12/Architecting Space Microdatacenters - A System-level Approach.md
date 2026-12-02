---
type: source
kind: paper
title: "Architecting Space Microdatacenters: A System-level Approach"
author: ["Bleier, Nathan", "Eason, Rick", "Lembeck, Michael", "Kumar, Rakesh"]
issued: 2025-03-01
publisher: "2025 IEEE International Symposium on High Performance Computer Architecture (HPCA)"
link: "http://dx.doi.org/10.1109/HPCA61900.2025.00099"
doi: "10.1109/hpca61900.2025.00099"
accessed: 2026-10-12
license: "https://doi.org/10.15223/policy-029"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Orbital data centres and space-based AI compute"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Architecting Space Microdatacenters: A System-level Approach

**Provenance.** Peer-reviewed HPCA 2025 paper. Draft by the dot, checked by claude-1 importer against the text of the author-hosted PDF (`https://rakeshk.crhc.illinois.edu/hpca25.pdf`): abstract, §§I–IX and acknowledgements. Figures and the typeset tables could not be viewed because page rendering was unavailable; table text came from the PDF text layer. Bibliographic fields are from `bib` on the IEEE DOI. This is a distinct follow-on to the same group's [[Space Microdatacenters]] (MICRO 2023), which it cites as reference [9]. That earlier paper sized the compute; this one models spacecraft total cost of ownership (TCO). The first author is listed as "Nathan Bleier" here and "Nathaniel Bleier" in the MICRO paper.

**Who is behind it.** Computer architects (Bleier, Kumar; University of Illinois ECE, with Bleier at the University of Michigan at publication) and aerospace engineers (Eason, Lembeck; Illinois Aerospace Engineering). The paper says its cost results "match well" with costs from the authors' own satellite efforts in the Laboratory for Advanced Space Systems at Illinois (LASSI). The acknowledgements thank Galorath, the Aerospace Corporation and JPL staff for advice on the SEER-Space and SSCM cost models. The text read for this note contains no funding statement. The authors proposed space microdatacenters (SµDCs) in their earlier paper and are modelling their own concept here. The cost model is only available "on request to anyone who can present an SSCM license", so independent checking is limited.

## Facts

- The abstract and conclusion say extremely heterogeneous accelerator designs "reduce SµDC TCO by 116×". §IV.B says the 116× figure is an energy-efficiency gain: "Heterogeneous architectures provide up to 116× on average — sufficient to achieve a 63% reduction in TCO". A 63% reduction is about a 2.7-fold cost reduction, not 116-fold. As of March 2025; original. ^f1
- A homogeneous "Global Accelerator" gives "an average 57.8× improvement to energy efficiency over the baseline — sufficient to achieve a 60% reduction in TCO" (§IV.B). Doubling the efficiency gain to 116× adds only three points of TCO reduction. Original. ^f2
- The accelerator design-space exploration is simulated: "A total of 7168 designs were evaluated". Accelerator energy is estimated with the Timeloop-Accelergy framework over Eyeriss-like designs, and the GPU baseline energy is measured on an RTX-3090 (§IV.B). Nothing was flown. Original. ^f3
- In their model, compute hardware is a tiny share of cost: "< 1% of TCO is in computer hardware", while "over a third of TCO is in power and thermal management" subsystems (§IV.B; see also §III). For terrestrial data centres they cite server costs of 57% to 72% of TCO and power costs of 7% to 13% (from Hardy et al., their ref. [30]). As of 2025; original modelling, with the terrestrial figures repeated from [30]. ^f4
- The TCO model extends the Aerospace Corporation's Small Satellite Cost Model (SSCM), which is "based on a survey of 68 small satellites" (§II). The authors added compute payload, optical inter-satellite links, heat-pump cooling and their knock-on effects on mass and power. They compared it with the commercial SEER-Space model and report power-plus-thermal subsystem shares of 34.3% and 33.4% (§II). Original. ^f5
- The workloads are Earth-observation CNN inference ("streaming, non-longitudinal applications", §IV.A), such as classification, object recognition, regression and segmentation, profiled on an RTX 3090. A 4 kW SµDC is sized to serve 64 EO satellites (Table III). It does not model AI training. Original. ^f6
- §VII models compute-node lifetimes as independent, identically distributed exponentials ("Xi ∼ Exp(λ)") and reports: "With ten physical nodes, the median time to system degradation is 0.25T". For 20 and 30 nodes it reports 0.8T and 1.25T, where T is the mean time to failure. The 99% degradation times are 0.46, 1.43 and 1.89 for n = 10, 20 and 30. Original. ^f7
- For radiation mitigation (§VIII), the cost comparison assumes triple- and dual-modular redundancy cost 3× and 2×, and "For software, we assume an overhead of 20%". It cites LEO doses of about 0.5 krad(Si)/yr behind 200 mils of aluminium. These are modelling assumptions, not reliability measurements. Original. ^f8

## Views

- Bleier, Eason, Lembeck and Kumar conclude that compute power, not hardware price, drives SµDC cost. Their reasoning is that every watt adds solar-array, radiator, structure, attitude-control and fuel mass, so in space the architectures with the highest FLOPs per watt give much higher performance per TCO dollar, even with poor FLOPs per dollar. On that basis they advocate "extreme heterogeneity" (one accelerator per network layer). The results come from their model and carry no uncertainty ranges (abstract, §§III–IV). ^v1
- They argue that COTS (non-radiation-hardened) compute is "strongly preferable" for SµDCs. They propose a split design: radiation-hardened flight control and a COTS payload, with software-based reliability, which they find has "small cost in terms of TCO" (§VIII). ^v2
- They argue that, because compute is cheap relative to the spacecraft, spare compute can be carried at "near zero cost" to improve availability. They also find that a distributed set of smaller SµDCs beats one monolithic SµDC on TCO (by about 10%) unless learning-curve progress is pessimistic (ratio 0.85) (§§VI–VII). ^v3

## Summary

The paper asks how a server-class computing satellite should be designed once whole-spacecraft cost is counted. It extends the Aerospace Corporation's SSCM so that compute power, heat-pump cooling and laser crosslinks propagate into power, structure, attitude-control and propulsion mass. With that model, cost grows sublinearly with compute power (a 20× power increase gives under 4× cost), and compute hardware is under 1% of TCO. The authors conclude that energy efficiency is the main design lever, the reverse of terrestrial data centres, where server purchases dominate.

They then search 7168 simulated accelerator designs for a set of Earth-observation CNNs. A single best accelerator reaches 57.8× the GPU baseline's energy efficiency (60% TCO cut). Per-layer heterogeneous accelerators reach 116× (63% TCO cut). The abstract and conclusion restate the second result as a "116×" TCO reduction, which the paper's own numbers do not support. Further sections model collaborative constellations, where imaging satellites pre-filter data such as cloudy frames (1.31–1.74× TCO improvement), and a distributed rather than monolithic architecture under Wright's-law learning effects. They also cover spare compute for availability and radiation strategy, favouring COTS hardware with software mitigation.

The paper is a useful counterweight to energy-only pitches for orbital AI compute. In this model the binding costs are power generation and heat rejection, and its reliability treatment is simple. Its workloads are small-batch Earth-observation inference, so it says little directly about frontier training clusters in orbit.

## Key numbers

- 116× energy efficiency gives a 63% TCO reduction; 57.8× gives 60% (§IV.B; f1, f2).
- 7168 simulated accelerator designs (§IV.B; f3).
- Compute hardware < 1% of TCO; power and thermal > one third (§IV.B; f4).
- SSCM based on 68 small satellites; power plus thermal share 34.3% (SSCM-SµDC) vs 33.4% (SEER-Space) (§II; f5).
- Collaborative constellation improves TCO 1.31–1.74×; distributed vs monolithic about 10% (abstract, §§V–VI).
- Median time to degradation 0.25T, 0.8T and 1.25T for 10, 20 and 30 nodes (§VII; f7).
- Software radiation-mitigation overhead assumed at 20% (§VIII; f8).

## Methods and limits

- Headline inconsistency (f1): the abstract's "reduce SµDC TCO by 116×" conflicts with §IV.B, where 116× is energy efficiency and the TCO reduction is 63%.
- §VII arithmetic (check by claude-1 importer): under the paper's own model with ten nodes and no spares, all ten must survive. The time to first failure is then exponential with rate 10λ, so its median is ln 2/10 ≈ 0.069T, not the stated 0.25T. The paper's 99% figure for n = 10 (0.46) does equal ln(100)/10 ≈ 0.46, so the median looks like the outlier. The independence assumption also excludes common-mode failures such as shared power or thermal faults (compare the shared-enclosure overheating in [[Deciphering the Enigma of Satellite Computing with COTS Devices - Measurement and Analysis]]).
- Table I, as extracted from the PDF text layer, reads "PBOL = PEOL × (1 − r)l". Multiplying would make beginning-of-life power smaller than end-of-life power, yet §III says beginning-of-life power requirements "increase exponentially" with lifetime, which needs division. The typeset table could not be viewed, so this may be an extraction artefact.
- Accelerator energies are simulated and baselines are terrestrial GPUs. The cost model is a regression on historical small satellites and is not publicly available. Radiation overheads are assumed, not measured.
