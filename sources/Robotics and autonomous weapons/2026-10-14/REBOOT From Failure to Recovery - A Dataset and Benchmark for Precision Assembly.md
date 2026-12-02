---
type: "source"
kind: "paper"
title: "REBOOT: From Failure to Recovery - A Dataset and Benchmark for Precision Assembly"
author: ["Ofori-Ampofo, Nana Yaw Owusu","Kahou, Samira Ebrahimi","Thekinen, Joseph"]
issued: "2026-09-18"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.22591"
arxiv: "2609.22591"
accessed: "2026-10-14"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# REBOOT: From Failure to Recovery - A Dataset and Benchmark for Precision Assembly

## Provenance

Imported from `dot 2026-10-14/REBOOT - Recovery Dataset Without Tested Recovery Learning.md`. Two quoted fact blocks were checked against [arXiv v1, September 18, 2026; HTML text including selected appendices.](https://arxiv.org/html/2609.22591v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

NSERC, CIFAR and Schulich Momentum funding; University of Calgary computing acknowledged.

## Facts

- REBOOT contains 2,160 trajectories across 18 install/remove tasks with an expert/recovery ratio of "1:1" (§4). Recovery episodes intentionally re-enact failures observed in expert-trained policies and then show operator correction (§3.5). As of September 18, 2026; original dataset report. ^f1

- Phase boundaries and failure modes were annotated by "a single graduate student" who collected the dataset and reviewed each episode (Appendix A.3). As of September 18, 2026; original annotation-method disclosure, without an inter-annotator reliability result. ^f2

## Views

Attributed to Ofori-Ampofo, Nana Yaw Owusu; Kahou, Samira Ebrahimi; Thekinen, Joseph. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors report 16% installation versus 56% removal success and emphasize phase-specific failure analysis. Treat these as descriptive, not an isolated causal effect of precision. Symmetry grouping in §5 also contradicts Table 10 for M12 and NEMA connectors.

Library inference: valuable hypothesis-generating resource for manufacturing bottlenecks. Neither balanced recovery data nor expert corrections establish autonomous recovery performance or safe production operation. Fixed laboratory conditions and limited bimanual coverage constrain transfer. ^v1

## Summary

REBOOT is a precision-assembly dataset organized around both successful performance and failures followed by human recovery. Nine connector or fastening objects each appear in install and remove variants, giving 18 tasks. Collection uses a stationary WidowX bimanual platform and synchronized camera and proprioceptive observations. Each task has 60 expert demonstrations and 60 recovery episodes. The recovery data are deliberately staged from failure types observed during autonomous policy rollouts, then corrected by a teleoperator; they are not autonomous recoveries.

The benchmark divides trajectories into five phases and records when execution first departs from an expert trajectory. Three policy families trained on expert demonstrations are compared through phase completion and task success. The authors report lower success on installation than removal and concentration of failures in contact-rich placement. Those descriptions motivate targeted recovery supervision, but the paper leaves the most effective way to train on recovery data for future work.

The resource is useful for diagnosing where precision manipulation breaks down and designing recovery-learning experiments. Interpretation should retain several limits. Annotation comes from one collector, without an inter-rater check. Collection fixes lighting, camera positions and object sets; sustained bimanual manipulation is sparsely represented. Depth is recorded but unused in reported policy training. Quantitative confidence is reduced by conflicting rollout denominators and inconsistent symmetry groupings. The paper does not establish production reliability, autonomous recovery success or robustness to realistic factory variation.

## Key numbers

- 2,160 trajectories, 18 tasks, 1:1 expert/recovery mix (§4, f1).

## Methods and limits

- Expert-only imitation-policy evaluation; deliberately re-enacted failure/recovery data, not tested recovery learning.
- Fixed laboratory conditions, single annotator, limited bimanual coverage, internal denominator/group inconsistencies.

## Source check

- Verified additional discrepancy: §4 says 20 rollouts per task/policy; §5, figure caption and A.7 say 15, with 810 total. Preserve discrepancy.
- §5.1 explicitly treats learning from recovery trajectories as future work; A.7 is training on expert-only demonstrations.
- §5 symmetry groups contradict §3.3 and Figure 2; do not present symmetry inference as settled.
