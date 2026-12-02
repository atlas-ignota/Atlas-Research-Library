---
type: "source"
kind: "paper"
title: "RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies"
author: ["Chen, Tianxing", "Chen, Yue", "Li, Zixuan", "Tang, Junyuan", "Su, Kailun", "Lu, Haoran", "Wan, Weijie", "Chen, Baijun", "Liu, Songling", "Yan, Haowen", "Su, Honghao", "Dou, Zhiyang", "Wang, Kaixuan", "Zhang, Dandan", "Liu, Yunze", "Qin, Yan", "Liang, Qiwei", "Wu, Qiwei", "Lin, Zijian", "Lin, Wenwei", "Wang, Yuran", "He, Minghua", "Wu, Tianshu", "Wu, Ruihai", "Zhou, Jingquan", "Lei, Kai-Chong", "Yu, Haibao", "Ji, Yuanfeng", "Jin, Weiyang", "Lin, Guanyu", "Li, Xiaofan", "Xiong, Qi", "Xu, Renjing", "Li, Zhongyu", "Chai, Wenhao", "Xie, Enze", "Wang, Ziwei", "Mu, Yao", "Dong, Hao", "Matusik, Wojciech", "Ding, Mingyu", "Ding, Wenbo", "Luo, Ping", "Tomizuka, Masayoshi"]
issued: 2026-07-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.04434"
arxiv: "2607.04434"
accessed: 2026-10-15
tier: 1
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
license: "arXiv.org nonexclusive distribution licence (current abstract record)"
---

# RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies

## Provenance
Imported from `inbox/dot 2026-10-12/RoboDojo - Measurement Design and Verification Boundaries.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: §§3.1.3/3.2.1 and hidden-layout description.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read benchmark design, evaluation, integrity rules, leaderboard, efficiency and stability sections in v3; appendices/code not audited. Academic benchmark developers with incentives to promote their platform. July snapshot, not capability ranking.

## Facts
- The suite includes 42 simulated and eighteen physical tasks; these are not matched counterparts: not intended to measure direct sim-to-real transfer (§3.2.1). Exact excerpt checked: "not intended to measure direct sim-to-real transfer" (§3.2.1). [Read source](https://arxiv.org/html/2607.04434v3). Source edition dated 2026-07-08; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Simulation aggregates across the five capability dimensions (§3.1.3), not equally across tasks. Scores include partial progress; success is separate. Exact excerpt checked: "across the five capability dimensions" (§3.1.3). [Read source](https://arxiv.org/html/2607.04434v3). Source edition dated 2026-07-08; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors argue standardized evaluation improves reproducibility. Moderate weight within tested hardware and policies; aggregate stability can conceal unstable task-level estimates. ^v1

## Summary
RoboDojo standardizes multiple capability dimensions and physical evaluations. Its simulation and real tasks do not constitute matched transfer pairs.

The suite includes 42 simulated and eighteen physical tasks; these are not matched counterparts: not intended to measure direct sim-to-real transfer (§3.2.1). Simulation aggregates across the five capability dimensions (§3.1.3), not equally across tasks. Scores include partial progress; success is separate.

Authors argue standardized evaluation improves reproducibility. Moderate weight within tested hardware and policies; aggregate stability can conceal unstable task-level estimates.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment. The source checks covered §§3.1.3/3.2.1 and hidden-layout description. Any broader attribution should preserve this reading boundary and the source's own distinction between evidence, assumptions, and recommendations.

## Key numbers
- The suite includes 42 simulated and eighteen physical tasks; these are not matched counterparts: not intended to measure direct sim-to-real transfer (§3.2.1). (Checked fact f1.)
- Simulation aggregates across the five capability dimensions (§3.1.3), not equally across tasks. Scores include partial progress; success is separate. (Checked fact f2.)

## Methods and limits
- Importer reading: §§3.1.3/3.2.1 and hidden-layout description.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Hidden layouts are an auxiliary consistency check (§3.3), while published layouts provide primary scores. Verified publication additionally requires artifacts and repeat evaluations; unverified results remain separate. ^f3
- **Dot draft; not sampled in this import.** Physical trials use ten attempts per task and three independent evaluators under a double-blind protocol (§3.2.3). ^f4
- **Dot draft; not sampled in this import.** Aggregate repeated-run success-rate standard deviation was at most 1.3 percentage points, but individual-task variability was larger: 23.1 for the maximum task standard deviation in one policy (§6.4, Table 6). ^f5

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

**Library interpretation.** Require protocol, verification status, date and aggregation rule alongside any leaderboard claim.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/pdf/2607.04434](https://arxiv.org/pdf/2607.04434). The library does not contain a new complete reproduction from this pass.

