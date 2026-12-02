---
type: source
kind: paper
title: "GigaWorld-1: A Roadmap to Build World Models for Robot Policy Evaluation"
author: ["GigaWorld Team","Ma, Angyuan","Wang, Boyuan","Li, Bohan","Ni, Chaojun","Li, Guo","Huang, Guan","Zhao, Guosheng","Li, Hao","Li, Hengtao","Liu, Jingyu","Lu, Jiwen","Deng, Qiuping","Yu, Tingdong","Xu, Xuancheng","Zhou, Xinyu","Xu, Xiuwei","Chen, Xinze","Wang, Xiaofeng","Tian, Xiaoyu","Wang, Yang","Chang, Yifan","Zhou, Yukun","Ye, Yun","Wu, Zhenyu","Wu, Zhanqian","Zhu, Zheng"]
issued: 2026-07-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.02642"
arxiv: "2607.02642"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot policy evaluation"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# GigaWorld-1: A Roadmap to Build World Models for Robot Policy Evaluation

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read v1 main HTML, equations, tables and captions. Figures/code/releases unaudited.

## Who is behind it

Developers introducing their own model and WMBench; independent code/data reproduction not performed.

Draft’s assessment: Developer-authored preprint introducing its own benchmark/model; controlled comparisons, limited independent validation.

## Facts

- Corpus has “2,989 paired trajectories” across eight tasks; episode-disjoint splits. Section 4.1. The 324,000 count refers to rollout segments, chained approximately 20–30 per episode, not independent physical trials. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Headline “14.9%” compares Plus with Wan; improvement over strongest Cosmos baseline is 11.6%. Section 6.5.1. Outcome is a six-diagnostic average, not robot success or policy-ranking correlation. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Judge achieves “87.80% exact agreement” with human ordinal ratings. Section 5.1; 99.16% allows an adjacent score, not exact correctness. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Authors emphasize action-conditioned consistency and memory over photorealism alone. Useful design hypothesis; evidence does not establish replacement of physical safety testing. ^v1

Analyst: WMES itself combines outcome agreement with visual fidelity. Correlations with visual metrics partly reflect this definition; measure failure sensitivity and held-out policy selection separately. ^v2

## Summary

GigaWorld-1 studies whether action-conditioned video models can evaluate robot policies. WMBench pairs real trajectories with generated rollouts, using held-out episodes and outcome-balanced data. A human ordinal score combines outcome agreement with visual fidelity; a tuned language-vision judge approximates those ratings. The reported exact agreement is lower than its adjacent-score agreement, and neither metric certifies every task judgment. The headline gain compares a normalized average of six video diagnostics against Wan, with a smaller gain against the strongest Cosmos baseline. It therefore differs from physical success improvement or policy-ranking accuracy. Memory and action representations aim to reduce errors accumulating through autoregressive rollout. The paper proposes a scalable evaluator architecture, while generated segments are dependent within episodes and visual metrics overlap the score's definition. Prospective policy selection and rare safety failures require separate validation.

## Key numbers

- 2989 trajectories/8tasks;324000segments; exact agreement87.80%, adjacent99.16%.

## Methods and limits

- Developer benchmark; diagnostics differ from safety outcomes.

Draft’s additional limits: Final closed-loop comparison covers four tasks with subtasks. No rare-catastrophe guarantee. Data-mixture gains partly reflect photometric consistency, which the paper elsewhere excludes as misleading; inspect the metric choice before using its training recommendation.

## Source check — 2026-10-14

- f1: verified (Section4.1). 324000 count is segments, chained20–30 per episode. [Primary passage](https://arxiv.org/html/2607.02642v1).
- f2: verified (Section6.5.1). Versus Wan;11.6% versus Cosmos; six-diagnostic average. [Primary passage](https://arxiv.org/html/2607.02642v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2607.02642).
- [Source edition / access route](https://arxiv.org/html/2607.02642v1).
