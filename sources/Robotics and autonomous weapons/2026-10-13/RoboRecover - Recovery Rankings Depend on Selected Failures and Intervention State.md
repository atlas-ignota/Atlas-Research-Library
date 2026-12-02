---
type: "source"
kind: "paper"
title: "RoboRecover: Benchmarking Robot Policy Recovery under Execution Deviations"
author: ["Li, Yang","Zhao, Chen","Wang, Zhuoran","Wang, Jiankang","Shao, Chao","Lin, Yihan","Shen, Haitao","Zhang, Jing"]
issued: "2026-09-24"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.28952"
arxiv: "2609.28952"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies","Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# RoboRecover: Benchmarking Robot Policy Recovery under Execution Deviations

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. Editions/copies: [arXiv edition](https://arxiv.org/html/2609.28952).

**Who is behind it.** Benchmark developers; affiliations and funding not audited.

## Facts

- Introduction confirms 2,000 scenarios, 1,000 per platform and 800/200 splits; difficulty uses four reference policies and five trials each. Exact excerpt: "intermediate difficulty" ([Section4.4,PolicyDifficultyFiltering](https://arxiv.org/html/2609.28952)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- UnifoLM's 98.83% initial-state success versus 48.00% recovery is confirmed. Exact excerpt: "initial-state success rate" ([Introduction and Section5.2](https://arxiv.org/html/2609.28952)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Authors: initial-state success does not determine recovery. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: reference filtering narrows the represented failure distribution. This is an importer inference. ^v2

## Summary

RoboRecover asks whether a policy can continue an original manipulation task from intermediate states produced by execution deviations. It reconstructs recovery points by replaying recorded action prefixes while preserving the task instruction and success criterion. The benchmark contains 2,000 scenarios across RoboTwin and LIBERO, with 1,000 per platform and fixed 800/200 training/test splits. Reference-policy screening retains intermediate difficulty, using four policies and five trials each. Platform test distributions differ: RoboTwin contains natural scenarios, whereas LIBERO also includes action-perturbed and human-constructed cases. UnifoLM achieves 98.83 percent nominal initial-state success but only forty-eight percent recovery in the checked comparison.

The mechanism exposes states that nominal successful trajectories underrepresent, including altered object relationships and partially invalidated progress. Its inferential target is recovery on selected, reconstructable deviations. Reference-policy filtering makes the set informative for comparing policies, but also makes scores conditional on those reference policies and selection choices. Excluding easy or apparently unrecoverable cases prevents interpreting the result as an unconditional deployment recovery rate. The source also describes intervention concepts involving earlier-state reversion and corrective trajectories, which should remain distinct from evaluating an unchanged policy at the same recovery point.

## Key numbers

- Introduction confirms 2,000 scenarios, 1,000 per platform and 800/200 splits; difficulty uses four reference policies and five trials each. (Section4.4,PolicyDifficultyFiltering; see Facts.)
- UnifoLM's 98.83% initial-state success versus 48.00% recovery is confirmed. (Introduction and Section5.2; see Facts.)

## Methods and limits

Action-prefix state reconstruction, reference-policy filtering and matched task goals.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. A subsequent helper retry verified the bibliography and retraction status. Its first-publication date is kept separate from the edition read in the cited passages.

- Preserve the source distribution difference: the RoboTwin test set contains Natural scenarios, while LIBERO contains Natural, action-perturbed and human-constructed scenarios.
