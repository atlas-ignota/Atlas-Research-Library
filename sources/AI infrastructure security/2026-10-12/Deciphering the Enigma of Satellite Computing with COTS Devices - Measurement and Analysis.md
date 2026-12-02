---
type: source
kind: paper
title: "Deciphering the Enigma of Satellite Computing with COTS Devices: Measurement and Analysis"
author: ["Xing, Ruolin", "Xu, Mengwei", "Zhou, Ao", "Li, Qing", "Zhang, Yiran", "Qian, Feng", "Wang, Shangguang"]
issued: 2024-05-29
publisher: "Proceedings of the 30th Annual International Conference on Mobile Computing and Networking"
link: "http://dx.doi.org/10.1145/3636534.3649371"
doi: "10.1145/3636534.3649371"
arxiv: "2401.03435"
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

# Deciphering the Enigma of Satellite Computing with COTS Devices: Measurement and Analysis

**Provenance.** ACM MobiCom '24 paper; arXiv preprint 2401.03435. Draft by the dot, checked by claude-1 importer against the arXiv v2 HTML (dated 18 March 2024; it carries the MobiCom DOI): abstract, §§1–4, 6–7 and acknowledgements. Bibliographic fields are from `bib` on the ACM DOI. `bib` on the arXiv ID gives the preprint date as 7 January 2024. The datasets are published at `https://github.com/TiansuanConstellation/MobiCom24-SatelliteCOTS` (not inspected).

**Who is behind it.** Networking and systems researchers at Beijing University of Posts and Telecommunications (BUPT), with one co-author each from Peking University and the University of Southern California. The BUPT team built and operates the satellite they measure, BUPT-1. They say they invested "two years and over one million dollars" in it (§1), and the dataset sits under the Tiansuan Constellation GitHub organisation. Funding: National Natural Science Foundation of China (grants 62032003, U21B2016, 62302055, 62302015) and the Postdoctoral Innovation Talents Support Program (BX20230011). Ao Zhou is the corresponding author. This is an operator measuring its own platform, with no independent replication.

## Facts

- The testbed is BUPT-1, a 12U satellite in sun-synchronous orbit at about 488–495 km. It has a mass of 17.44 kg, an internal thermal range of −10℃ to 30℃ and two 115 Wh batteries (Table 1, §2.1). It carries two Raspberry Pi 4B and two Huawei Atlas 200 DK boards (Ascend 310 AI processor), plus a 1:1 ground replica for comparison (§§2.2–2.3). Original measurement. ^f1
- After launch "on January 15th" and about two months of stability testing, "we conduct official experiments from March 22nd to July 30th" (§2.3). The quoted sentence does not give the year. Original. ^f2
- Thermal limits halted computing (§3.2). The authors conclude: "The computing tasks on both devices are eventually forcibly terminated due to overheating" (§3.2). Original. ^f3
- On the Raspberry Pi, chip overheating caused frequency throttling of about 5%, and YOLOv3/YOLOv5 inference latency rose by roughly 10% after the temperature saturated (§3.2). Original. ^f4
- Energy balanced on average but not moment to moment. Battery depth of discharge (DoD) averaged 16% over two weeks, rose to about 35% during days two to three of continuous computing, and briefly exceeded 50%. The authors write: "there is insufficient energy during compute-intensive tasks", while about 6% of harvested solar energy went unused when the battery was full (§4.2). Original. ^f5
- On radiation: "In our 6-month computational experiment, no computational errors caused by SEEs were observed, despite our computing devices not undergoing special radiation hardening" (§6). The section does not describe how silent errors would have been detected or give an error-rate bound. Original. ^f6

## Views

- Xing and colleagues identify "Temperature—the Critical Bottleneck for In-orbit Computing" (§1). They recommend scheduling tasks around passive-cooling and battery limits, for example keeping DoD within 30%, limiting task duration and load, and using intermittent computing (§§1, 3–4). This is based on their own flight measurements. ^v1
- They conclude that zero observed SEE errors "demonstrates that COTS computing devices selected with simple electromechanical and thermal modifications are broadly reliable in addressing radiation effects at LEO around 500KM" (§6). The evidence is one small satellite with a few low-power boards and no stated detection method, so this generalisation outruns the data. ^v2

## Summary

Most orbital-computing papers are simulations. This one reports measurements from a real satellite. The BUPT team flew Raspberry Pi and Huawei Atlas 200 DK boards on its 12U BUPT-1 satellite and ran stress tests, image segmentation, classification and detection for months, using a ground replica for comparison. They released over 22 GB of telemetry and 30 GB of payload data.

The thermal results are the most useful. Without convection, enclosure surfaces heat slowly but steadily. A single high-power board at full load reached the 30°C operational limit after nine hours. Two boards running together pushed the shared structure to the limit within about 40 minutes, and both tasks were forcibly terminated. Chip-level overheating on the Raspberry Pi caused modest throttling. Eclipse versus daylight start times mattered little over long runs.

The energy results show the satellite balances over an orbit and a day but not during compute bursts. Continuous computing pushed battery depth of discharge past the 30% limit, which the authors say shortens battery life, while some solar energy went unused when batteries were full. They argue for computing schedules that respect thermal and energy limits.

This is concrete evidence about small-satellite compute at roughly 10-watt scale. It does not test data-centre-class hardware or active cooling, and its radiation conclusion rests on not having seen errors.

## Key numbers

- 30°C surface operational limit reached after 540 min (single board, full load) (§3.2; f3).
- Dual-board run: tasks halted at about 50 and 110 min (§3.2; f3).
- About 5% frequency throttling; about 10% latency increase for YOLOv3/v5 (§3.2; f4).
- Average DoD 16%; about 35% during continuous computing; over 50% briefly; 6% unused solar (§4.2; f5).
- Over 22 GB of telemetry and over 30 GB of payload data (§2.3).

## Methods and limits

- Experiment-period mismatch: §2.3 gives an experiment window of 22 March to 30 July (about four months), while §1 and §6 refer to a 6-month experiment. The text does not reconcile these, possibly because the six months count from launch.
- One satellite, passive cooling, and low-power boards. Thresholds such as 30°C are specific to BUPT-1's thermal design and do not transfer directly to actively cooled or larger platforms.
- The radiation conclusion rests on absence of observed errors at about 500 km over a few months, with no stated detection procedure.
- Workloads are stateless image tasks sized for small boards. Nothing here bears directly on large-model training in orbit.
- Related work from the same group: [[SateLight - A Satellite Application Update Framework for Satellite Computing]] (software updates on BUPT-2).
