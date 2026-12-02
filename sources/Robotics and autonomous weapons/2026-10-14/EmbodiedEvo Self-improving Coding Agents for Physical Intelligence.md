---
type: source
kind: paper
title: "EmbodiedEvo: Self-improving Coding Agents for Physical Intelligence"
author: ["Li, Wenyi","Chi, Yizhe","Zheng, Youjie","Liu, Chunyu","Wang, Xiaoqiu","Gao, Mingju","Jiang, Zheng","Hong, Deyao","Xiao, Calvin","Yang, Kaisen","Na, Qinhuai"]
issued: "2026-10-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.18867"
arxiv: "2610.18867"
license: "CC BY 4.0"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot capabilities and production outlook"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# EmbodiedEvo: Self-improving Coding Agents for Physical Intelligence

**Provenance.** Einsia/Tsinghua developer preprint checked in exact arXiv v1 HTML. Reading scope: Read abstract/introduction, evaluation setup, main paired outcomes and Appendix E accounting; code, figures and full traces not inspected.

**Who is behind it.** Header lists Navers Lab, Einsia.AI and Tsinghua University; authors develop and evaluate their experience-harness method. Simulation and leaderboard comparisons, no physical deployment demonstrated.

## Facts

- Full evaluation has 2,100 episodes with one seed; each test starts fresh with "read-only experience and no reset" (§4.1). (§4.1, Evaluation scales and Inputs and budgets; as of 2026-10-13; original source). ^f1
- Matched development comparisons raise success from 8.50% to 30.17%; cost amounts are "estimates, not invoices" and exclude experience acquisition (Table 8; Appendix E). (Table 8; Appendix E Tokens and expense; as of 2026-10-13; original source). ^f2

## Views

- Li and colleagues argue reusable Skills and Lessons improve physical-task coding without updating model parameters; they distinguish acquiring experience from applying it. ^v1

## Summary

EmbodiedEvo studies whether stored experience can help an automated coding workflow solve physical-intelligence tasks in simulation. The checked evidence concerns the system’s experience representation and the comparison it enables. This is distinct from a robot learning reliably from unrestricted physical experience. Performance and expense claims need their particular baselines; differences from raw-history prompting do not directly establish lower real-world development or deployment costs.

Li and colleagues argue reusable Skills and Lessons improve physical-task coding without updating model parameters; they distinguish acquiring experience from applying it.

Library assessment based on the imported draft and sampled checks: Five development scenes/task limit generalization; category weighting differs from pooled episode success. Cache assumptions drive cost savings; acquisition, latency and deployment costs remain outside that estimate. Frozen test artifacts prevent online accumulation across test scenes; this is harness reuse, not weight learning.

One playground scene/task produces frozen artifacts; paired development scenes and 50 test scenes/task. Category-balanced simulation outcomes; no independent replication or hardware. Cost calculation assumes fixed token/cache rates and excludes playground acquisition.

Read abstract/introduction, evaluation setup, main paired outcomes and Appendix E accounting; code, figures and full traces not inspected.

## Key numbers

- No quantitative effect estimate is established by the sampled passages; this source’s contribution here is conceptual or institutional.

## Methods and limits

One playground scene/task produces frozen artifacts; paired development scenes and 50 test scenes/task. Category-balanced simulation outcomes; no independent replication or hardware. Cost calculation assumes fixed token/cache rates and excludes playground acquisition.

## Source check

Two quoted draft facts were checked against the primary text. 53% is expense reduction relative to raw history; total-token reduction is 11.3%. Similar observed performance is explicitly not formal equivalence.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.18867v1)
