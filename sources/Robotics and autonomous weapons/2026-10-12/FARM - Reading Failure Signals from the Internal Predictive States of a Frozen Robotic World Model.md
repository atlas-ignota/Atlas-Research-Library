---
type: source
kind: paper
title: "FARM: Reading Failure Signals from the Internal Predictive States of a Frozen Robotic World Model"
author: ["Pei, Haoran", "Luo, Mingrui", "Wang, Senbao", "Lv, Haoran", "Guo, Jie", "Zhong, Sheng", "Ci, Ruixi"]
issued: 2026-09-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.11445"
arxiv: "2609.11445"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# FARM: Reading Failure Signals from a Frozen Robotic World Model

**Provenance.** An arXiv preprint (v1, 10 September 2026), with no venue stated. Code is at https://github.com/HaoranPei-casia/FARM (not examined). The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib` and read the full v1 PDF (§§I–V, Tables I–IV) with `fetch-source`. It checked every quote. Lowered from tier 2 to 3: an incremental preprint in a crowded method cluster.

**Who is behind it.** Six authors are at the Institute of Automation, Chinese Academy of Sciences (Beijing); Haoran Lv is at Harbin Institute of Technology. There is no funding, acknowledgements or competing-interest statement. The developers evaluate their own method. The Franka results reuse the public data released with [[SAFE - Multitask Failure Detection for Vision-Language-Action Models]].

## Facts

- Method and data: FARM "trains only a 33,985-parameter supervised readout over frozen VLA-JEPA predictive states" (Abstract). The simulation benchmark has "500 trajectories (246 Success/254 Failure) from 10 LIBERO manipulation tasks". One LIBERO-10 task "on which the execution policy almost never fails" was swapped for another (§IV-A), so the failure rate is near 50% by construction. ^f1
- Transfer to new tasks is weaker. In the matched comparison, FARM's pooled AUROC is 83.70 on seen tasks and 65.67 on the three strict-unseen tasks (Table III). "On the three strict-Unseen tasks, STAC-Single ranks first in zero-shot evaluation" (§IV-C), with 68.28. With 35 labelled target trajectories per task, FARM reaches 75.78 (Table III). ^f2
- Real robots (Table IV, pooled AUROC). Zero-shot transfer on Franka (778 rollouts from SAFE's public data) gives 51.58 (FARM-Core) and 55.89 (FARM-Expanded); readout adaptation with target labels gives 75.78. On PIPER X with π0*.6, FARM-Core scores 41.35, below chance, while FARM-Expanded scores 84.70. The authors say "Zero-shot transfer is not uniform" (§V). ^f3
- What is scored on real robots: on PIPER X, "the score at the recorded terminal frame represents each episode"; SO-101 uses one terminal-aligned 0.7 s history (§IV-D). Early warning is tested only in simulation. With 25% of each episode observed, pooled AUROC is 75.07 (§IV-E, Fig. 5). ^f4
- Latency: "FARM adds 0.2256 ms mean CUDA time" once the world-model state exists. The measurement "excludes world-model inference, WM-state extraction, preprocessing, transfer, and controller overhead" (§IV-E). ^f5

## Views

- **Pei et al. (CASIA): world-model internals can be reused for monitoring.** They conclude "the results support frozen robotic world-model states as reusable features for execution monitoring" (§V). They also state that "strict-Unseen task shift remains harder than matched Seen evaluation" and that "FARM also requires access to internal world-model states and labeled outcomes to train or adapt its readout" (§V). ^v1
- **The authors: response is out of scope.** A deployment may continue, intervene, recover or reset on the score, but "the downstream response policy is separate from the readout studied here" (§III-E). Future work includes "how FARM scores can be coupled to intervention or recovery policies" (§V). ^v2
