---
type: source
kind: paper
title: "A Human-in-the-Loop Confidence-Aware Failure Recovery Framework for Modular Robot Policies"
author: ["Banerjee, Rohan", "Palempalli, Krishna", "Yang, Bohan", "Fang, Jiaying", "Abdullah, Alif", "Silver, Tom", "Dean, Sarah", "Bhattacharjee, Tapomayukh"]
issued: 2026-02-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.10289"
arxiv: "2602.10289"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0 (arXiv listing and PDF notice)"
tier: 3
areas: ["Robotics and autonomous weapons"]
topics: ["Robot recovery skills, rollback and human assistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# A Human-in-the-Loop Confidence-Aware Failure Recovery Framework for Modular Robot Policies

**Provenance.** An arXiv preprint (v1 10 February 2026 per `bib`). The v2 PDF read here (13 March 2026) is the camera-ready of the HRI '26 paper: *Proceedings of the 21st ACM/IEEE International Conference on Human-Robot Interaction*, Edinburgh, 16–19 March 2026, DOI 10.1145/3757279.3788668 (`bib` verified). The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib` on both identifiers and read the v2 PDF's main text (§§1–9) and acknowledgements with `fetch-source`. It checked every quote. The appendices (calibration procedure, workload model, full synthetic results) were not read. Lowered from tier 2 to 3: a small-sample HRI study in a narrow assistive domain.

**Who is behind it.** Rohan Banerjee, Krishna Palempalli, Bohan Yang, Jiaying Fang, Alif Abdullah, Sarah Dean and Tapomayukh Bhattacharjee are at Cornell; Tom Silver is at Princeton. Bhattacharjee's group works on robot-assisted feeding. Funding comes from several NSF grants (including a CAREER award), a LinkedIn Research Award, a PCCW Affinito-Stewart Award, an AI2050 Early Career Fellowship at Schmidt Sciences, and NIH (NICHD, T32HD113301) (Acknowledgments). The studies were IRB-approved. The authors evaluate their own framework.

## Facts

- Objective: the framework picks which module to ask a human about and whether to ask at all, minimising "the weighted sum of the query cost" and the task cost (§3). Human feedback is structured: "we replace the module output with the expert feedback" (§3). ^f1
- Real system: a four-module bite-acquisition pipeline of "food type identification (GPT-4o), bounding box selection (GroundingDINO), skill selection (GPT-4o), and skill parameter selection (RT-1)" on a Kinova arm (§8). Each plate allowed "a maximum of 3 acquisition attempts per item" (§8). ^f2
- Participants: the first in-lab study had "10 participants without mobility limitations", with limits emulated "using occupational therapy resistance bands". The second had "10 additional participants", and the system was deliberately given "a faulty food detector". The in-home study had "2 individuals with mobility limitations requiring feeding assistance" (§§8–8.3). ^f3
- Results: in study 1, "Our method achieved the highest user satisfaction, significantly lower mental/physical workload than Always Query, and higher subjective success than Never Query" (Wilcoxon, §8.1). In study 2, it achieved "significantly higher task performance, lower workload, and higher satisfaction than Confidence Query" (§8.2). ^f4
- Assumptions: expert confidence is set to 1.0 for the deployed design, and the synthetic studies "also assume no noise in the expert" (§§6, 8). The authors map the framework onto "a large multi-robot swarm system" only on paper, through the synthetic results (§9). ^f5
- Open items: "future work could explore conformal prediction" for calibration, and "longer-term user studies may further differentiate human-in-the-loop algorithms" (§9). ^f6

## Views

- **Banerjee et al. (Cornell, Princeton): weigh robot uncertainty against human effort.** Their results, they write, show how "explicitly reasoning about both robot uncertainty and human effort can enable more efficient and user-centered failure recovery in collaborative robots" (Abstract). The evidence is two 10-person lab studies and two home users. ^v1
- **The authors: modular robots are easier to repair with human help.** Modular systems are "more interpretable than end-to-end vision–language–action (VLA) policies, and thus more amenable to structured failure recovery" (§1). ^v2
