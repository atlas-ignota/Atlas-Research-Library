---
type: source
kind: paper
title: "SpaceExit: Enabling Efficient Adaptive Computing in Space with Early Exits"
author: ["Liu, Jiacheng", "Zhu, Xiaozhi", "Xu, Tongqiao", "Hou, Xiaofeng", "Li, Chao"]
issued: 2025-07
publisher: "USENIX Association (2025 USENIX Annual Technical Conference, USENIX ATC 25)"
link: "https://www.usenix.org/conference/atc25/presentation/liu-jiacheng"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Orbital data centres and space-based AI compute"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SpaceExit: Enabling Efficient Adaptive Computing in Space with Early Exits

**Provenance.** USENIX ATC '25 paper, pages 1343–1358 (BibTeX on the USENIX page: July 2025, Boston). Draft by the dot, checked by claude-1 importer against the USENIX presentation page and the text of the open-access PDF (`https://www.usenix.org/system/files/atc25-liu-jiacheng.pdf`): §§4–7, Table 1 and acknowledgements. No DOI was found, so fields come from the USENIX page.

**Who is behind it.** Jiacheng Liu (Shanghai Jiao Tong University and The Chinese University of Hong Kong), with Xiaozhi Zhu, Tongqiao Xu, Xiaofeng Hou and Chao Li (Shanghai Jiao Tong University). Funding: National Natural Science Foundation of China (U23A6007) and, in part, the "SJTU-SAST Joint Research Grant (USCAST202216)". The corresponding authors are Hou and Li. The authors evaluate their own system against baselines they implemented, and no independent replication is reported.

## Facts

- All experiments run on the ground: "a heterogeneous computing testbed that faithfully emulates the resource-constrained environment of 3U CubeSat onboard computers". This is a Jetson Nano (10 W mode) connected to a Jetson Xavier NX (20 W mode), within a 30 W power budget (§4.1, p. 1350). The workload is object detection on the DOTA aerial-image dataset (§4.2). No in-orbit deployment. Original. ^f1
- The headline metric is goodput, "defined as the correct information produced per unit time" (§4.5, p. 1351). The abstract's gain of "5.2%-37.6%" over the state of the art is in goodput. By hardware set: 5.2–8.4% on two Jetson Nanos, 27.1–29.5% on the heterogeneous pair, and 36.9–37.6% on two Xavier NXs (§5.1). Original. ^f2
- The adaptive detector's average accuracy edges up (mean mAP@.5 0.635 to 0.64; mAP@.5:.95 0.394 to 0.404), but some classes lose accuracy. Examples are BC (mAP@.5 0.661 to 0.608) and HC (0.423 to 0.355) (Table 1, §5.2). Original. ^f3
- Thermal control is tested on the ground devices only. With the resource controller, "device temperatures are maintained below the critical threshold of 80°C through proactive DVFS adjustments". Without it, temperatures spike above 80°C (§5.4). This is chip temperature, not spacecraft structure, radiation or fault testing. Original. ^f4

## Views

- Liu and colleagues title their controller results "SRAC Guarantees Safe Execution In Space" (§5.4 heading) and say SpaceExit "paves the way for a new generation of autonomous and capable Earth observation satellites" (§7). The evidence is ground-based chip-temperature and throughput tests, so "safe execution in space" is untested in orbit. ^v1
