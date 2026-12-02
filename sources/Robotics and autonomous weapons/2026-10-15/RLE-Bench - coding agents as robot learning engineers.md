---
type: "source"
kind: "paper"
title: "RLE-Bench: A Qualifying Exam for Coding Agents as Robot Learning Engineers"
author: ["Ma, Haitong","Gao, Chenxiao","Qiang, Rushi","Dai, Bo","Li, Na"]
issued: "2026-09-28"
publisher: "arXiv"
arxiv: "2609.34210"
link: "http://arxiv.org/abs/2609.34210"
accessed: "2026-10-15"
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot policy evaluation"]
found-by: "dot"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-by: "codex-2"
edition: "2609.34210v1"
---

# RLE-Bench: A Qualifying Exam for Coding Agents as Robot Learning Engineers

## Provenance
Dot draft checked against frozen v1 methods/findings, B.1 and selected task cards by delegated reader; root read model-harness and session-improvement passages. Code, plots, raw trajectories and current leaderboard were not audited.

## Who is behind it
Ma and colleagues at Harvard/Georgia Tech develop and run their own engineering benchmark. Automation-oriented framing and harness selection affect interpretation; independent replication was not assessed.

## Facts
- Evaluates "11 model–harness combinations" (§4.1) across 51 tasks, nine families and four workflows: control, policy development, perception/estimation and mechanical design. As of 2026-09-28; original study report. ^f1
- Scores are "not uniformly success percentages" (Appendix B.1): average tasks within families, families within workflows, then equally weight workflows. As of 2026-09-28; original study report. ^f2
- Reports improvement in "29 of 36 sessions" (§4.3), but robustness-track official scores fall 19/41 points below development scores for LIBERO/RoboTwin. As of 2026-09-28; original study report. ^f3
- Authors specify "exclusively in simulation" (§5); hidden evaluation varies conditions, scaffolds, budgets and privileges vary. As of 2026-09-28; original study report. ^f4

## Views
- Ma and colleagues attribute leaders' advantages partly to visual grounding and emphasize weaknesses in coupled mechanical consequences. Case studies and configured model–harness comparisons do not isolate architecture or training causes. More development rollouts correlating with better scores does not identify the benefit of buying additional compute. Stated confidence is not quantified. ^v1

## Summary
RLE-Bench broadens coding-agent evaluation beyond a single policy-learning score. It covers control, policy development, perception/estimation and mechanical design. The overall index averages within task families and workflows; heterogeneous task metrics make it unsuitable for reading as a direct probability of job completion or hardware success.

The development feedback service is associated with substantial improvement during sessions, but the paper also reports development-to-official gaps under robustness perturbations. This is evidence about how configured agents use feedback and where that feedback generalizes, not proof that additional rollout purchases have a causal benefit. Model and harness change together in the comparisons, and task scaffolds, budgets and privileges differ.

Every task is evaluated in simulation. Hidden conditions make the benchmark more demanding than replaying training examples, yet do not establish manufacturing autonomy, physical deployment safety or sufficient breadth to replace robotics engineers. Coupled mechanical consequences remain a reported weakness. The note preserves the v1 evidence rather than extrapolating to an uninspected live leaderboard. The benchmark is a useful bounded capability surface whose physical-transfer and intervention requirements remain open.

## Key numbers
- 11 model–harness combinations, 51 tasks, nine families/four workflows (§4.1, f1); improvement in 29/36 sessions (§4.3, f3).

## Methods and limits
Developer benchmark in simulation; heterogeneous metrics and unequal configurations. Robustness-track official scores below development by 19/41 points for LIBERO/RoboTwin (f3).
