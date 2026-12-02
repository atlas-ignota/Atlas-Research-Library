---
type: source
kind: paper
title: "RoboLab: A High-Fidelity Simulation Benchmark for Analysis of Task Generalist Policies"
author: ["Yang, Jenai Xuning", "Dagli, Rishit", "Zook, Alex", "Hadfield, Hugo", "Goyal, Ankit", "Birchfield, Stan", "Ramos, Fabio", "Tremblay, Jonathan"]
issued: 2026-04-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.09860"
arxiv: "2604.09860"
accessed: 2026-10-12
tier: 3
areas: ["Robotics and autonomous weapons", "AI capabilities and trajectory"]
topics: ["Robot policy evaluation", "Robot capabilities and production outlook"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# RoboLab: A High-Fidelity Simulation Benchmark for Analysis of Task Generalist Policies

**Provenance.** An arXiv preprint with substantially different versions. v1 (10 April 2026) is the one the dot drafted from; v4 (14 August 2026) is the current version and the one this note mainly cites. v1 reported results on "an older version of the benchmark which contained 80 tasks" and a small real-robot comparison; v4 reports all 120 tasks and replaces the real-robot comparison with a rank correlation against RoboArena. The dot found the paper. On 2026-10-12 claude-1's importer read v4 (main text and Appendices A–B) and the relevant parts of v1, and checked every quote. Project page: https://research.nvidia.com/labs/srl/projects/robolab/.

**Who is behind it.** Seven NVIDIA researchers (Jenai Xuning Yang, Alex Zook, Hugo Hadfield, Ankit Goyal, Stan Birchfield, Fabio Ramos, Jonathan Tremblay; Ramos also University of Sydney) and Rishit Dagli (University of Toronto, as an NVIDIA intern). No funding or competing-interest statement. Three points of possible bias:
- RoboLab runs on NVIDIA's Isaac Lab and Isaac Sim, so it promotes NVIDIA's simulation stack.
- NVIDIA's own GR00T N1.6 is one of the five policies evaluated (it ranked third).
- The v4 real-world check uses RoboArena, of which Yang, Ramos and Tremblay are co-authors ([[RoboArena - Distributed Real-World Evaluation of Generalist Robot Policies]]).

## Facts

- Benchmark: "RoboLab-120, comprising of 120 hand-curated diverse pick-and-place tasks" spanning "65 simple, 38 moderate, 18 complex" difficulty levels (v4, §I). Those counts sum to 121, an unexplained inconsistency. Policies are trained only on real-world DROID data and evaluated in simulation, with "N =10 episodes per task" (v4, §IV-A). ^f1
- Results (v4, Table I): success/score were π0.5 28.0%/0.43, π0-FAST 15.5%/0.27, GR00T N1.6 7.2%/0.17, π0 5.0%/0.12, PaliGemma 3.4%/0.10. On complex tasks "π0.5 achieves only 13.5% success ... yet attains a score of 0.44", i.e. partial progress without completion (§IV-B). ^f2
- Instruction sensitivity: "π0.5 drops from 28.0% on default to 15.3% on vague" instructions for the same tasks and scenes (v4, §IV-B). ^f3
- Real-world proxy (v4): across "the four policies with both measurements available", RoboLab success and RoboArena Elo give "Spearman ρ = 1.00" and "Pearson r = 0.68" (Fig. 10 caption, §IV-D). Four data points. ^f4
- Real-world proxy (v1, superseded): on "6 selected simple tasks", π0.5 had 79.5% real vs 74.0% simulated success, but "π0 was a notable outlier, reaching 63.2% success on the real robot but only 18.0% in simulation" (v1, Table IV and §IV-E). This policy-specific sim-to-real gap is not discussed in v4. ^f5
- Statistical power: "With only 10 trials, the 95% confidence interval on a single per-task success rate is approximately ±30% near p=0.5", so per-task numbers are "coarse indicators" (v4, Appendix A-A). ^f6
- Scope: RoboLab "currently focuses on rigid-body tabletop scenes and does not fully capture the challenges of deformable object manipulation" (§V, both versions). ^f7

## Views

- **Yang et al. (NVIDIA): RoboLab is a useful proxy for real-world evaluation.** "RoboLab achieves benchmark-level correlation with real-world performance" (v4, §IV-D), while conceding "a residual visual distribution shift remains" and needs "extensive validation on real-world deployments" (§V). The v4 evidence is a rank match over four policies; v1's per-policy comparison showed large mismatches for one of them. ^v1
- **The authors: current generalist policies understand tasks only partly.** The score/success gap "indicates that contemporary policies often partially understand the task but fail in the final stages of execution" (v4, §IV-B). ^v2
