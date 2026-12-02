---
type: "source"
kind: "paper"
title: "How Inference Compute Shapes Frontier LLM Evaluation"
author: ["McFadyen, Jessica","Jorgensen, Ole","Coppock, Harry","Wei, Kevin","Ududec, Cozmin"]
issued: "2026-06-16"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.17930"
arxiv: "2606.17930"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification","AI inference cost and energy","Agent execution budgets and costs"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How Inference Compute Shapes Frontier LLM Evaluation

**Provenance.** Main worker and parallel reader checked [v3, July 16](https://arxiv.org/html/2606.17930v3), cyber methods, results and limitations. Also read AISI's [July 2 presentation](https://www.aisi.gov.uk/blog/more-compute-more-capability-why-ai-agent-evals-need-to-account-for-test-time-compute). These are related analyses, with differing samples; presentation-only results are identified below.

**Who is behind it.** UK AI Security Institute researchers, with additional Oxford/Harvard affiliations. Government evaluation, not a model vendor's own grading.

## Facts

- Paper uses "71 capture-the-flag tasks" and "a single long-horizon cyber range" (§2.4), with 50M/100M target-model token caps (Table 2). June–July 2026; reanalysis of earlier AISI cyber data. ^f1
- Cyber task performance continued improving for "all ten models"; range progress for "three of five models" (§3.1.2). Same paper/data provenance. ^f2
- AISI presentation: "No model we tested could complete it until it was given a compute budget of at least 30M tokens." (longer-task discussion). July 2 analysis of The Last Ones simulated range, estimated at 20 human-expert hours; observed sample-specific floor. ^f3
- Presentation reports current-frontier 80% narrow-task horizon rising from roughly 2 to 14 human hours with 2.5M→50M token caps (Figure 6B; "80% time horizon"). Original July 2 fitted analysis, not an independently replicated catastrophe threshold. ^f4

## Views

- Authors recommend capability curves across matched budgets and explicit feedback/scaffold reporting (§4.3); low-budget scores can underestimate capability. ^v1

## Summary

The paper studies serial and parallel inference allocation, compaction and correctness feedback across several domains. Cyber data are reused from earlier evaluations. Target-model input, output and reasoning tokens count toward budgets; judge tokens do not. The paper has five trajectories per task and an oracle-like feedback condition for cyber.

The related July presentation adds useful budget-sensitive horizon analyses. Its 78-task/11-model human-duration comparison differs from the paper's 71-task/10-model cyber sample. Its human-time power-law claim is marked forthcoming, so it should not be treated as a published universal conversion.

Library interpretation: 30M tokens is the earliest observed completion budget among tested models in one supplied-access simulated network. It is neither the minimum for all models nor the resource requirement for a large real-world attack. Tokens, provider charges, GPU-hours and achieved FLOPs remain different measures. [[Leading Open-Weight Models on Cyber - AISI July 2026]] further shows that cheap open-model trajectories can stall before completing that range.

For a monitoring proposal, the appropriate unit of concern would have to connect a measured workload to a particular risk-relevant capability. A cap used to keep an evaluation affordable is insufficient evidence for choosing that trigger.

The evidence should follow the demonstrated endpoint when reused in later strategy notes.

## Key numbers

- Paper: 71 tasks, ten models, 50M-token cap; one range, five models, 100M cap (f1–f2).
- Presentation: ≥30M observed range completion; ~2→14-hour fitted horizon (f3–f4).

## Methods and limits

Controlled tasks, feedback and token censoring; no real defenders, catastrophic endpoint or hardware-based dangerous-capability floor.
