---
type: source
kind: paper
title: "Towards Generalizable Safety in Crowd Navigation via Conformal Uncertainty Handling"
author: ["Yao, Jianpeng", "Zhang, Xiaopan", "Xia, Yu", "Wang, Zejin", "Roy-Chowdhury, Amit K.", "Li, Jiachen"]
issued: 2025-08-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.05634"
arxiv: "2508.05634"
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

# Towards Generalizable Safety in Crowd Navigation via Conformal Uncertainty Handling

**Provenance.** An arXiv preprint (v1, 7 August 2025). The CoRL 2025 version is in *Proceedings of The 9th Conference on Robot Learning*, PMLR 305:4206–4225 (confirmed on proceedings.mlr.press/v305/yao25a.html; that PDF was not read). The arXiv listing carries an "arXiv admin note: text overlap with arXiv:2407.17460", an earlier preprint that was not read. The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib` and read the v1 PDF with `fetch-source`: main text, and Appendices E–L in part (Appendices A–D and M were not read). It checked every quote. Lowered from tier 2 to 3: a simulation-centred method paper whose real-robot results are qualitative.

**Who is behind it.** Jianpeng Yao, Xiaopan Zhang, Yu Xia, Zejin Wang, Amit K. Roy-Chowdhury and Jiachen Li (corresponding author) are at the University of California, Riverside. The arXiv text has no acknowledgements, funding or competing-interest statement. The developers ran all evaluations.

## Facts

- What is constrained: rather than limiting collisions directly, "we impose constraints on the cumulative intrusions of the robot into other agents’ uncertainty areas" (§3.2). Those areas come from adaptive conformal inference with "a coverage parameter α = 0.1, corresponding to 90% coverage in prediction errors" (Appendix E). Coverage of pedestrian prediction errors is not the same as collision-free navigation. ^f1
- Simulation results: "we evaluate 1250 samples across 5 random test seeds" for models from three training seeds (§4.3). In distribution, the GST variant has a 96.93% success rate and a 2.93% collision rate (Table 1). With 20% of pedestrians rushing at up to 2.0 m/s, its collision rate is 12.75% (Table 2). The authors note their method "generates paths with higher TR, NT, and PL compared to RL baselines" (§4.3), meaning more timeouts and longer times and paths. ^f2
- Training assumption matters. A model trained with pedestrians who avoid the robot collides in 49.52% of tests when pedestrians ignore it, against 2.93% for the model trained with non-reactive pedestrians (Appendix J, Table 5): "nearly half of the test cases result in collisions". ^f3
- Real robot: a Mecanum-wheel ROSMASTER X3 running ROS 2, linked by router to a laptop GPU, with a 6 Hz 2D LiDAR. "We apply the model to the robot without further fine-tuning, using only basic clipping and smoothing" (§4.6). Appendix L describes outdoor runs qualitatively; the importer found no real-world success or collision counts. ^f4
- Stated limits: arbitrary-shape obstacles and perception errors are unsolved, and "the space of possible distributional shifts is vast and cannot be exhaustively tested". The authors plan larger real-world tests and "will also employ metrics such as the intervention rate" (§6). ^f5

## Views

- **Yao et al. (UC Riverside): modelling prediction uncertainty makes learned navigation robust.** Their thesis is that "by properly accounting for the uncertainties of pedestrians, a robot can learn safe navigation policies that are robust to distribution shifts" (Abstract). They hedge it in §6: "while our strategy effectively mitigates OOD performance degradation, it does not yet eliminate it". ^v1
- **The authors: train against inattentive pedestrians.** They argue for non-reactive training pedestrians because "some pedestrians may ignore the robot (e.g., when they are using their mobile phones while walking)" (Appendix J). ^v2
