---
type: source
kind: paper
title: "LadderMan: Learning Humanoid Perceptive Ladder Climbing"
author: ["Zhao, Siheng","Zhang, Yuanhang","Lu, Ziqi","Abbeel, Pieter","Duan, Rocky","Sreenath, Koushil","Wang, Yue","Liu, C. Karen","Shi, Guanya"]
issued: 2026-06-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.05873"
arxiv: "2606.05873"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot capabilities and production outlook","Robot evaluation inputs, supervision and resource accounting"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# LadderMan: Learning Humanoid Perceptive Ladder Climbing

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main text, tables, appendices and figure captions; videos/code not independently verified. Amazon FAR–university preprint, evaluated by system developers; strong capability demonstration, limited operational assurance.

## Who is behind it

Amazon FAR and university collaborators; system developers report climbing and teleoperation experiments.

## Facts

- Real-world Table 2 reports 9/10, 6/10 and 7/10 successes on three ladders, using “randomized initial poses”. Section 4.3; simulation's higher rates are separate. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- On-ladder work uses “teleoperated upper-body motion targets”, with another policy stabilizing the lower body. Section 3.4. This is not autonomous maintenance planning. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Policies run onboard Jetson Orin, but depth-model deployment uses an “NVIDIA RTX 4090 GPU”. Appendix B.1; end-to-end onboard independence is not established. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- Current climbing “does not yet extend to vertical ladders”. Section 5. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors emphasize generalization from one reference motion and near-human climbing speed. Moderate weight for tested inclined ladders; speed comparison involves only two human subjects, not occupational productivity. ^v1

## Summary

LadderMan learns inclined-ladder climbing from a single reference motion through expert tracking, distillation and reinforcement learning. A depth-based policy uses foundation-model perception to improve transfer to physical ladder geometries. Real trials demonstrate climbing across three ladders, with important variation in success rates and small denominators. On-ladder work uses a separate dual-agent policy: one component stabilizes the body while another tracks teleoperated upper-body targets. Manipulation demonstrations therefore do not establish autonomous maintenance planning. The deployed policies run on Jetson Orin, but depth inference uses an RTX 4090; full onboard independence is not shown. Simulated generalization and near-human traversal speed support a capability claim within tested conditions, while vertical ladders remain outside demonstrated scope. Communication loss, fall containment, task chaining and occupational reliability have no corresponding measurements in the inspected text.

## Key numbers

- Table2 successes9/10,6/10,7/10; policies50Hz.

## Methods and limits

- Inclined ladders; teleoperation; external depthGPU.

Draft’s additional limits: Small trial counts, different ladder geometries and teleoperation constrain extrapolation. No demonstrated communication-loss response, fall containment, human-injury threshold, long-duration reliability or autonomous task chaining.

## Source check — 2026-10-14

- f1: verified (Section4.3; Table2). 9/10,6/10,7/10 across three physical ladders. [Primary passage](https://arxiv.org/html/2606.05873v1).
- f2: verified (Section3.4). Exact quotation and its immediate context hold. [Primary passage](https://arxiv.org/html/2606.05873v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2606.05873).
- [Source edition / access route](https://arxiv.org/html/2606.05873v1).
