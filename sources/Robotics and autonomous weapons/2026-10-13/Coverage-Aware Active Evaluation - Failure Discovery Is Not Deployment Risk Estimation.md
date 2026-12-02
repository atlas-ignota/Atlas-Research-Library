---
type: "source"
kind: "paper"
title: "Coverage Aware Active Evaluation for Failure Discovery with Paired Systems"
author: ["Parashar, Anjali","Luo, Rachel","Sharma, Apoorva","Veer, Sushant","Schmerling, Edward","Sobolewski, Carson","Yu, Mingxin","Fan, Chuchu","Pavone, Marco"]
issued: "2026-08-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.13719"
arxiv: "2608.13719"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Coverage Aware Active Evaluation for Failure Discovery with Paired Systems

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read v1 task definitions, quadruped result/caption, coverage metric, and Appendix H; proofs, code and videos not audited. Editions/copies: [arXiv edition](http://arxiv.org/abs/2608.13719); [arXiv edition](https://arxiv.org/html/2608.13719v1).

**Who is behind it.** Author affiliations shown in v1: MIT LIDS and NVIDIA Research. Method developers evaluate their own method; funding not checked.

## Facts

- Figure caption gives 30 samples total, 10 initially random, two seeds. Exact excerpt: "two seeds" ([Figure 4](https://arxiv.org/html/2608.13719v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Physical velocity-tracking failures can reflect activation of obstacle avoidance. Exact excerpt: "stopping due to obstacle avoidance" ([Appendix H, Figure 11](https://arxiv.org/html/2608.13719v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Parashar and colleagues propose combining proxy correction and support-aware exploration to discover likely, varied target failures within a testing budget. No quantitative confidence level was stated in the passages examined. ^v1
- Checker assessment: a failure label triggered by protective obstacle avoidance should not automatically count as a dangerous behavior; feature-space spread does not establish exhaustive hazard coverage. This is an importer inference. ^v2

## Summary

This paper studies how to find varied failures under a limited budget when cheap proxy systems disagree with expensive target systems. It learns a local correction to proxy failure signals from paired evaluations, then uses an acquisition objective intended to balance failure likelihood with scenario diversity. In the physical quadruped experiment, the comparison uses only two seeds and 30 target samples, including ten initially random samples. The reported diversity measure is based on pairwise distance in the selected scenario representation. This should be interpreted as diversity within that representation, rather than a count of all underlying failure mechanisms. A further distinction matters: some quadruped tracking failures occur because obstacle avoidance stops motion at a boundary. The results support targeted evaluation design, but do not independently establish deployment-risk frequencies or complete safety coverage.

The proxy-target distinction varies across the experiments. SIMPLER compares two photorealistic simulator environments, whereas the quadruped experiment pairs simulated policy behavior with hardware tracking. Driving tasks use other forms of low-cost or synthetic proxy information. Consequently, success in correcting one mismatch does not demonstrate correction of every sim-to-real gap. The acquisition process deliberately enriches the tested set for failures; its inferential target is the number and diversity of discovered cases under a budget, rather than the average failure probability under an independently specified deployment distribution.

## Key numbers

- Figure caption gives 30 samples total, 10 initially random, two seeds. (Figure 4; see Facts.)

## Methods and limits

Proxy-corrected surrogate and support-aware acquisition; comparisons include nuPlan, SIMPLER, quadruped and KITTI. Quadruped: 30 samples and two seeds. Coverage uses feature-space distances.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read v1 task definitions, quadruped result/caption, coverage metric, and Appendix H; proofs, code and videos not audited. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.
