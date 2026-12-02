---
type: source
kind: paper
title: "Space Microdatacenters"
author: ["Bleier, Nathaniel", "Mubarik, Muhammad Husnain", "Swenson, Gary R", "Kumar, Rakesh"]
issued: 2023-10-28
publisher: "56th Annual IEEE/ACM International Symposium on Microarchitecture"
link: "http://dx.doi.org/10.1145/3613424.3614271"
doi: "10.1145/3613424.3614271"
accessed: 2026-10-12
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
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

# Space Microdatacenters

**Provenance.** Peer-reviewed MICRO '23 paper (ACM, 16 pages). Draft by the dot, checked by claude-1 importer against the text of the author-hosted PDF (`https://passat.crhc.illinois.edu/micro23.pdf`): abstract, §§1, 5–7, 9–10 and acknowledgements, with §8 skimmed. Figures were not viewed. Bibliographic fields are from `bib` on the ACM DOI. This paper first makes the case for space microdatacenters (SµDCs). The same group's follow-on cost-model paper, [[Architecting Space Microdatacenters - A System-level Approach]] (HPCA 2025), is a distinct work with its own note.

**Who is behind it.** Four authors at the University of Illinois Urbana-Champaign, led by computer architect Rakesh Kumar's group. The acknowledgements thank Michael Lembeck, Rick Eason (later co-authors of the HPCA paper), Stanley Wu and Ramakrishna Kanungo. The text read for this note contains no funding statement and no competing-interest statement. The authors are proposing their own architecture, and the paper argues for it against alternatives (compression, early discard, bigger RF links).

## Facts

- The workload set is restricted: "We consider only ‘memoryless’ applications which process a single frame at a time using only the single frame’s data" (§5). There are ten non-longitudinal RGB and hyperspectral Earth-observation (EO) applications, most of them CNN inference. Longitudinal change-detection workloads needing stored history are excluded, and no AI training is modelled. Original. ^f1
- Small EO satellites lack the power to run these applications on board. The authors find "only one application can be supported at 3 m resolution with a power budget typical of a small satellite" without high early discard (§5). Power figures come from a Jetson AGX Xavier, where "To approximate the GPU power consumption, we used the utilization data along with the reported maximum power" (§5). Original. ^f2
- The 4 kW SµDC budget covers compute only: "The power budget of 4KW is for computing, not the entire satellite". The authors estimate other components "may add up to 1KW more" (§6, footnote 2). Original. ^f3
- Their main sizing result is that one RTX 3090-based 4 kW SµDC "can support the computation needs for a majority of our applications for most resolutions, especially when used in conjunction with early discard" (§6). This assumes a 64-satellite constellation, one image per satellite every 1.5 s, and no images downlinked to Earth. Original. ^f4
- On cost, they find that "Even with 99% early discard, downlink at current commercial rates would cost the constellation operator over $1000 per minute at 10 cm resolution" (§6). As of 2023; original estimate. ^f5
- Communication, not compute, becomes the bottleneck. Inter-satellite links below 100 Gbit/s "are often insufficient to support even a single EO satellite for high data rates" in a ring topology (§7). Original. ^f6
- The radiation analysis models overheads: Figure 16 compares "software-based radiation hardening with overhead of 20%" against 2× and 3× redundancy. At 30 cm resolution and 50% early discard, the SµDC count rises from 3 to 5 and 8 under double and triple redundancy (§9). These are assumed overheads, not flight measurements. Original. ^f7

## Views

- Bleier, Mubarik, Swenson and Kumar argue that future high-resolution EO data cannot be downlinked, given ground-station capacity and cost. They also argue that compression, early discard and larger RF antennas do not close the gap, so ground computation should move to dedicated compute satellites (abstract, §§3–6). They claim SµDCs "scale with technology and architectural developments", unlike compression or RF approaches (§9). ^v1
- They propose three remedies for the link bottleneck: k-list topologies, splitting SµDCs, and moving SµDCs to geostationary orbit (abstract, §8). ^v2
- They "anticipate software-based radiation hardening will be the most common solution" for SµDCs and believe non-hardened COTS GPUs and accelerators are usable in LEO, citing Xavier radiation tolerance (§9). ^v3
- They argue GPUs are not the best architecture. They report a Qualcomm Cloud AI 100 is 18.25× more energy-efficient than the RTX 3090 on MLPerf workloads and recommend energy-efficiency-focused accelerators (§9). The follow-on HPCA paper develops this line. ^v4

## Summary

The paper starts from a data problem. Planned high-resolution Earth-observation constellations will produce far more imagery than ground stations can receive or than operators can afford to downlink. The authors test conventional fixes and find them insufficient at fine resolutions: compression, early discard of uninteresting frames, and larger RF links. They then ask whether the ground processing could happen in orbit.

Measuring ten representative EO applications on a Jetson AGX Xavier and an RTX 3090, they find small EO satellites cannot generate enough power to run most applications on board. They therefore propose SµDCs: large computing satellites that receive imagery over inter-satellite links and process it in space. A single 4 kW SµDC handles most applications at most resolutions if early discard is used. Finer resolutions need several SµDCs, up to "Space Station" class.

The catch is communication. In a ring topology, the links next to the SµDC limit how many imaging satellites it can serve, so links below 100 Gbit/s often cannot carry even one satellite's high-resolution stream. The proposed remedies are more incoming links, splitting SµDCs, or GEO placement. A discussion section covers chip architecture, radiation (software hardening assumed at 20% overhead) and orbital placement.

This is design-feasibility work on single-frame inference workloads. It has no spacecraft cost model, no thermal design and no flight data.

## Key numbers

- Ten memoryless EO applications (§5; f1).
- 4 kW compute budget plus up to 1 kW for other subsystems (§6 fn. 2; f3).
- 64-satellite constellation, 1.5 s frame period (§6; f4).
- Over $1000 per minute downlink cost at 10 cm resolution even with 99% early discard (§6; f5).
- Links below 100 Gbit/s insufficient at high data rates (§7; f6).
- 20% software hardening overhead; SµDC count 3 rises to 5 and 8 under 2× and 3× redundancy (§9; f7).
- Qualcomm Cloud AI 100 18.25× more energy-efficient than RTX 3090 (§9; v4).

## Methods and limits

- GPU timings and power are terrestrial measurements. Jetson power is approximated from utilization × maximum power. Compute is assumed to scale linearly with pixel count (§5).
- Results depend on the assumed resolution, early-discard rate, batch size, topology and link capacity. "A majority of applications" means not all at once on one SµDC.
- No cost, thermal or reliability validation. Radiation overheads are taken from the literature, and the paper relies on LEO dose estimates and Xavier radiation test reports.
- A small cross-paper inconsistency: this paper's Table 6 gives RTX 3090 utilization for Aircraft Detection as 6%, while the HPCA 2025 paper's Table III lists 26% with the same power and inference-time figures.
