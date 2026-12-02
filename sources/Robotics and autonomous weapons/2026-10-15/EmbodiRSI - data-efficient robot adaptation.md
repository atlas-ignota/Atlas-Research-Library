---
type: "source"
kind: "paper"
title: "EmbodiRSI: Recursive Self-Improvement for Data-Efficient Robot Adaptation"
author: ["Lang, Haoran","Lu, Haotao","Sang, Shiyu","Luo, Haoyang","Chen, Guo","Li, Qun","Yu, Jingyi","Shi, Ye","Wang, Jingya"]
issued: "2026-09-30"
publisher: "arXiv"
arxiv: "2609.38905"
link: "http://arxiv.org/abs/2609.38905"
accessed: "2026-10-15"
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot evaluation inputs, supervision and resource accounting"]
found-by: "dot"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-by: "codex-2"
edition: "2609.38905v3"
---

# EmbodiRSI: Recursive Self-Improvement for Data-Efficient Robot Adaptation

## Provenance
Imported dot draft; delegated reader checked v3 methods, experiments and Appendix D; root read original physical-evaluation and retained-data passages. Code, raw trials and held-out-workspace transfer were not audited.

## Who is behind it
Robot-learning developers evaluate their own system in a preprint, with publication and RSI-framing incentives. AI-assisted manuscript editing is disclosed; independent replication was not assessed.

## Facts
- Fourteen subtasks across three workspaces are tested "individually, not as complete tidying sequences" (§4); one policy serves each scene. As of 2026-09-30; original study report. ^f1
- Real-world tests use "ten physical trials" per task/setting (§4), without takeover/correction. Scene-balanced success is 83.1% after 400 simulated plus ten physical refinement trajectories per subtask, versus 75.0% with 200 real demonstrations (Table 2). As of 2026-09-30; original study report. ^f2
- Budgets count "retained successful trajectories" (D.1), excluding unsuccessful collection attempts; real refinement uses human corrections. As of 2026-09-30; original study report. ^f3
- Matched-count adaptive versus static collection yields +20.6 simulation points in S1/S3 only (Table 1); schedules are "fixed in advance" (§3.3.4). As of 2026-09-30; original study report. ^f4

## Views
- Lang and colleagues attribute benefits to feedback-directed experience. Matched counts do not match acquisition effort or isolate recovery from recollection. Subtask dispersion is not training-run uncertainty; shared policies are not independent replications. Stated confidence is not quantified. ^v1

## Summary
EmbodiRSI uses feedback-directed collection to adapt a scene-specific robot policy. Its useful comparison is between static collection and a pipeline that allocates experience to observed failures. Counts are matched in the reported simulation comparison, but collection effort is not: a retained successful trajectory is a different unit from an attempted rollout, human correction, operator time or compute expenditure.

The physical results concern individual subtasks in three prepared workspaces. They do not show a full tidying sequence surviving accumulated errors. Tests run without takeover, while the refinement data include human intervention. This separates independent execution of learned behaviors from autonomy in generating the next training set. The strongest data-efficiency headline is therefore conditional on the collection and retention rules.

The study is useful evidence that targeted feedback can improve narrow physical policies. It does not establish revision of the improvement algorithm, indefinite compounding gains, transfer to unseen workspaces or a twentyfold reduction in human labor. The subtask means also do not supply uncertainty across independent training runs.

## Key numbers
- Fourteen subtasks/three scenes; ten physical trials per task-setting; 83.1% versus 75.0% scene-balanced success (Table 2, f1–f2).

## Methods and limits
Developer experiment with scene-specific policies. Matched retained counts do not isolate recovery from recollection or match acquisition effort. No code or raw-trial replication.
