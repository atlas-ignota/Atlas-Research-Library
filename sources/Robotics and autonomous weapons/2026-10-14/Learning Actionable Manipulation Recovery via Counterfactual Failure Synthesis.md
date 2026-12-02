---
type: "source"
kind: "paper"
title: "Learning Actionable Manipulation Recovery via Counterfactual Failure Synthesis"
author: ["Li, Dayou","Lei, Jiuzhou","Wang, Hao","Liu, Lulin","Yang, Yunhao","Wang, Zihan","Liu, Bangya","Zheng, Minghui","Fan, Zhiwen"]
issued: "2026-03-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.13528"
arxiv: "2603.13528"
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

# Learning Actionable Manipulation Recovery via Counterfactual Failure Synthesis

## Provenance

Imported from `dot 2026-10-14/Dream2Fix - Synthetic Correction Scores Are Not Real-Robot Recovery Rates.md`. Two quoted fact blocks were checked against [arXiv v1 HTML, March 13, 2026; Dream2Fix generator, labels, metrics, Table III and physical Table IV.](https://arxiv.org/html/2603.13528v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Texas A&M leads, with University of Minnesota, UT Austin and other coauthors; author-controlled generator and evaluation.

## Facts

- Dream2Fix selects four failure categories because they can be "stably induced and reproduced" with current world models (§III-B1). As of March 13, 2026 v1; original design scope, not an exhaustive taxonomy of robot failures. ^f1

- Corrective labels are generated "deterministically from the injected perturbation parameters" (§III-B3). As of March 13, 2026 v1; original synthetic-supervision method using separate vision, dynamics and pose checks, whose acceptance is not a physical safety proof. ^f2

## Views

Attributed to Li, Dayou; Lei, Jiuzhou; Wang, Hao; Liu, Lulin; Yang, Yunhao; Wang, Zihan; Liu, Bangya; Zheng, Minghui; Fan, Zhiwen. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors argue filtered world-model failures can teach executable corrections. Promising bounded transfer; no training on the real test set is reported. Library inference: fine-tuned schema accuracy is neither autonomous task reliability nor verified safe recovery. The larger synthetic score should not replace the much smaller physical success rate in capability forecasts. ^v1

## Summary

Li and colleagues introduce Dream2Fix, a pipeline for generating failure-and-correction pairs from successful robot demonstrations. An action-conditioned world model receives selected perturbations near manipulation keyframes, producing synthetic failures in four categories. Corrections are derived from the injected perturbations. A filtering system checks intended failure, visual consistency, motion consistency, and joint constraints before using the paired data to fine-tune a vision-language model that outputs structured corrective actions.

The resulting dataset contains over 120,000 retained pairs after rejecting 41.9% of generated rollouts. Correction scores improve from 0.197 for GPT-4o to 0.813 on the synthetic test set. These scores give partial credit for some near-miss correction fields. On real videos, the trained model’s correction score is 0.472. Separate physical experiments test fifty failure cases per setting: recovery succeeds in 46% of benchmark failures and 40% of failures collected during OpenVLA deployment, compared with 36% and 30% for Gemini 3 Flash.

This is evidence that synthetic failure supervision can improve executable recovery for selected manipulation failures. It does not establish 81.3% real-robot success or complete autonomous-task reliability. The data generator, label rules, filters, and benchmarks are author-controlled; learned consistency checks cannot certify physical safety. Failure categories deliberately reflect what the world model can reproduce, and physical denominators contain selected failures rather than all deployment attempts.

## Key numbers

- Four selected failure categories (§III-B1).

## Methods and limits

- Synthetic perturbation-derived labels and an author-controlled generator/verifiers.
- Correction metric includes partial credit and differs from binary physical success.
- Narrow reproducible failures; learned kinematic and visual proxies do not establish safety.

## Source check

- Both sampled quotes hold.
- Table III confirms 0.813 synthetic and 0.472 real-video correction score; abstract wording risks blending the two endpoints.
- Table IV and §IV-D confirm 50 failure runs per setting and 46%/40% recovery vs Gemini 36%/30%; denominator is failures.
