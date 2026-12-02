---
type: "source"
kind: "paper"
title: "Training Deliberative Monitors for Black-Box Scheming Detection"
author: ["Sinha, Aditya","Naik, Akshat","Gillioz, Victor","Storf, Simon","Merkelbach, Kilian","Barton-Cooper, Rich","Højmark, Axel","Hobbhahn, Marius"]
issued: "2026-05-28"
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.29601"
arxiv: "2605.29601"
original: "https://arxiv.org/html/2605.29601v1"
version: "Read v1 dated 2026-05-28; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Training Deliberative Monitors for Black-Box Scheming Detection

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Training Deliberative Monitors for Black-Box Scheming Detection.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2605.29601v1); this is a source reading, without experimental replication.

## Who is behind it

Read original methods/results/limitations and selected dataset, cost, supervision and evaluation appendices. Apollo/MATS-affiliated developer evaluation, not independent validation. Figures, artifacts and replication unverified; no PDF saved. Bibliographic helper unavailable.

## Facts

- Qwen3-32B mean-OOD pAUROC@20 rises from 0.255 to 0.668 after SFT, then 0.703 after RL; RL is a smaller, nonuniform refinement (§4.1). Exact excerpt: "SFT provides the dominant gain" (§3.4, Model choices). As of 2026-05-28. original experiment result ^f1
- The Qwen3.5-27B result is 0.831 mean-OOD pAUROC@20 at estimated $2.78 per 1,000 evaluations; the cost is conditional rather than all-in operational expenditure. Exact excerpt: "under our inference cost assumptions" (§4.2). As of 2026-05-28. original result and cost model ^f2

## Views

- Authors argue distilling structured action-only deliberation into smaller monitors improves the low-cost oversight frontier; they explicitly leave adaptive robustness and collusion defenses open. ^v1

## Summary

This study trains action-only monitors with teacher-generated structured rationales, supervised distillation and optional RL. Gemini 2.5 Pro proposes rationales, and a Claude Sonnet 4.5 judge filters them (§3.3). On Qwen3-32B, mean-OOD pAUROC@20 improves from 0.255 to 0.668 with SFT and 0.703 after RL, which sometimes harms individual splits (§4.1). Qwen3.5-27B reaches 0.831 at estimated $2.78 per 1,000 evaluations (§4.2), below the strongest large prompted baseline. The metric integrates FPR 0–20%, not recall at a deployment threshold (§3.4). False positives on messy benign trajectories, inherited teacher/judge blind spots, synthetic data and untested adaptive adversaries limit transfer (§4.6; §5).

## Methods and limits

§3.1–§5, selected H.1/H.3/H.5 excerpts; main result figures not digitized; no replication.

Action-only visibility; synthetic/semi-synthetic control benchmarks; context limitations; shared teacher/judge blind spots; collusion/adaptive robustness untested; cost model conditional.

## Import checks and corrections

- 8,688 training examples appear in prose, but 6,395 OOD count and 28K exclusion were not checked in this pass; omit those numbers pending direct appendix verification. Core 0.255/0.668/0.703/0.831/$2.78 results are directly in main prose.

## Source and versions

- https://arxiv.org/html/2605.29601v1
