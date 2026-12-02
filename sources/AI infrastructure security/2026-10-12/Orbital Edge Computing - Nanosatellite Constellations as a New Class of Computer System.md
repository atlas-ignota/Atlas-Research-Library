---
type: source
kind: paper
title: "Orbital Edge Computing: Nanosatellite Constellations as a New Class of Computer System"
author: ["Denby, Bradley", "Lucia, Brandon"]
issued: 2020-03-09
publisher: "Proceedings of the Twenty-Fifth International Conference on Architectural Support for Programming Languages and Operating Systems"
link: "http://dx.doi.org/10.1145/3373376.3378473"
doi: "10.1145/3373376.3378473"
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

# Orbital Edge Computing: Nanosatellite Constellations as a New Class of Computer System

**Provenance.** Peer-reviewed ASPLOS '20 paper (16 pages). Draft by the dot, checked by claude-1 importer against the text of the author-hosted PDF (`https://abstract.ece.cmu.edu/pubs/oec-asplos2020.pdf`): abstract, §§1–2, 6, 7.1, 8–9 and acknowledgements. Bibliographic fields are from `bib` on the ACM DOI. Crossref's title omits the subtitle, so the full title here is taken from the paper. The simulator and artifact are on GitHub (`CMUAbstract/oec-asplos20artifact`, not inspected). This paper coined "orbital edge computing" and is cited as foundational by [[SpaceExit - Enabling Efficient Adaptive Computing in Space with Early Exits]] and both space-microdatacenter papers.

**Who is behind it.** Bradley Denby and Brandon Lucia of Carnegie Mellon University's Abstract research group (computer architecture and intermittent computing). "This work was generously funded by the Kavčić-Moura Endownment Fund with support from National Science Foundation Award #1629196" (Acknowledgements). It is academic advocacy for a new computing paradigm, supported by the authors' own simulator and measurements, not by flight results.

## Facts

- The experiments combine measurement and simulation. Each simulated nanosatellite carries a Jetson TX2. A DetectNet building-footprint detector is trained on SpaceNet imagery "and we evaluate performance on separate test data". Power and latency are measured on the TX2 with multimeters, running from a capacitor bank, and fed into the authors' physics-based simulator, cote (§6). No orbital deployment. Original. ^f1
- The simulated constellations have 250 or 1000 satellites in 97.3° polar orbits, using TLEs from Planet nanosatellites, with ground stations in two rings at 87°N and 87°S (§6). Original. ^f2
- The headline infrastructure result depends on discarding data on board. OEC reaches a low downlink-deficit plateau "with 24× fewer ground stations than a bent-pipe configuration" (§7.1). The OEC curves in Figure 6 are run with intelligent early discard that "leaves 5% to 25% of the data to downlink" (Figure 6 caption). Original. ^f3
- Bent pipes scale poorly: the bent-pipe architecture "requires 3.5× more ground stations to service 1000 nanosatellites than to service 250" (§7.1). The abstract also reports that computational nanosatellite pipelines "can reduce system edge processing latency over 617×". Original. ^f4
- The authors limit their scope: "this work has focused on nanosatellite constellations that share a single orbit and a single workload" (§9). Original. ^f5

## Views

- Denby and Lucia argue that the "bent-pipe" model (ground commands up, raw data down) breaks down as constellations grow, because of ground-station geometry, antenna size and harvested energy. They propose processing data at each camera-equipped satellite and organising satellites into pipelines that coordinate through shared physical models rather than crosslinks (abstract, §1). They present this as analogous to warehouse-scale computing for data centres (§1). ^v1
- They recommend future work on energy collection and storage, "radiation-hardened, machine-learning (ML) accelerators", and energy-efficient domain-specific accelerators. They also suggest studying heterogeneous workloads and clients, noting: "The high overhead of uplinking new ML models could be offset with federated learning techniques" (§9). ^v2

## Summary

The paper argues that large constellations of camera-equipped nanosatellites should become distributed edge computers. In the bent-pipe model, raw images wait on board until a ground station is in view. Contention for ground stations and limited downlink rates mean data piles up as constellations grow. Orbital edge computing puts a small GPU module on each satellite so it can run inference locally and downlink only data of interest.

The authors build cote, a simulator and runtime library that models orbits, Earth rotation, ground-station passes, solar energy harvesting and the energy and latency of sensing, computing and communication. They measure a Jetson TX2 running a building-detection CNN and feed those numbers into simulations of 250- and 1000-satellite polar constellations. With on-board discard leaving 5–25% of data to send, the simulated constellation reaches a low downlink backlog with about 24 times fewer ground stations than a bent-pipe design. Splitting work across satellites in pipelines hides per-frame processing latency. Energy, not just compute speed, limits ground-track coverage.

The paper is a systems design and simulation study. Its savings depend on how much data can safely be discarded and on the modelled orbit and ground geometry. It does not measure whether discarded images contained valuable information. [[Space Microdatacenters]] (ref. [54]) and [[Architecting Space Microdatacenters - A System-level Approach]] (ref. [19]) build on this framing.

## Key numbers

- 24× fewer ground stations with OEC, at 5–25% retained data (§7.1, Fig. 6; f3).
- 3.5× more ground stations needed by bent pipes when going from 250 to 1000 satellites (§7.1; f4).
- Over 617× edge-processing latency reduction from pipelines (abstract; f4).
- 250 or 1000 satellites at 97.3° inclination; ground rings at ±87° (§6; f2).

## Methods and limits

- All constellation-level results are simulated. Only the TX2 power and latency figures are measured, on the ground.
- One orbit, one workload (building footprints) and one hardware module (§9).
- Savings are conditional on the early-discard rate. Missed detections or discarded useful frames are not costed.
- The radiation suitability of the TX2 rests on prior work cited in §6, not on new tests.
