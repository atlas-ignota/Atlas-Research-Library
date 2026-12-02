---
type: source
kind: paper
title: "Unified Humanoid Fall-Safety Policy from a Few Demonstrations"
author: ["Xu, Zhengjie","Li, Ye","Lin, Kwan-yee","Yu, Stella X."]
issued: 2025-11-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.07407"
arxiv: "2511.07407"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Unified Humanoid Fall-Safety Policy from a Few Demonstrations

## Provenance

Imported from the dot draft `FIRM Humanoid Fall Safety - Recovery Success Is Not Bystander Safety.md`. Two quoted fact blocks were independently checked in [retrieved source text](https://arxiv.org/html/2511.07407v1); further analysis remains inherited, unreviewed dot reading.

## Who is behind it

The dot read preprint methods/results and benchmark/discussion appendices; not code/videos. Michigan system-developer evaluation. No funding disclosure located in read sections; authors have an incentive to emphasize their method’s advantages.

## Facts

- Section IV uses "4.5 million trajectory data pairs" after five demonstrations; few demonstrations does not mean little simulation training. (As published; original-source text checked 2026-10-14.) ^f1

- Table V reports real slippery-surface recovery "8/10" versus manufacturer controller "7/10"; both achieve ten of ten on mats. (As published; original-source text checked 2026-10-14.) ^f2

## Views

- Xu, Li, Lin, Yu / source view and reader assessment: Authors argue unified fall mitigation/recovery beats isolated skills. Simulation, ablations and hardware trials support feasibility, but baseline reproduction uncertainty weakens comparative claims. Wave-terrain success remains about 56%; twenty-kilogram payload success about 21%, contradicting an unqualified robustness reading. Weight and confidence judgments are the dot reader's; no separate author confidence estimate was extracted. ^v1

## Summary

The dot read preprint methods/results and benchmark/discussion appendices; not code/videos. Michigan system-developer evaluation. No funding disclosure located in read sections; authors have an incentive to emphasize their method’s advantages.

Section IV uses 4.5 million trajectory data pairs after five demonstrations; few demonstrations does not mean little simulation training.

Table V reports real slippery-surface recovery 8/10 versus manufacturer controller 7/10; both achieve ten of ten on mats.

Authors argue unified fall mitigation/recovery beats isolated skills. Simulation, ablations and hardware trials support feasibility, but baseline reproduction uncertainty weakens comparative claims. Wave-terrain success remains about 56%; twenty-kilogram payload success about 21%, contradicting an unqualified robustness reading.

impact/force proxies and standing success are not measured damage rates or bystander-injury safety. Ten trials per hardware condition cannot establish reliability. Proprioception-only control lacks visual hazard awareness; codebook and weak cross-motion composition constrain novelty. Momentary torque interruption with restored control does not demonstrate survival of power loss. Autonomous recovery may itself require supervision near people or obstacles.

## Key numbers

- Section IV uses "4.5 million trajectory data pairs" after five demonstrations; few demonstrations does not mean little simulation training. (Facts f1)

- Table V reports real slippery-surface recovery "8/10" versus manufacturer controller "7/10"; both achieve ten of ten on mats. (Facts f2)

## Methods and limits

Analyst: impact/force proxies and standing success are not measured damage rates or bystander-injury safety. Ten trials per hardware condition cannot establish reliability. Proprioception-only control lacks visual hazard awareness; codebook and weak cross-motion composition constrain novelty. Momentary torque interruption with restored control does not demonstrate survival of power loss. Autonomous recovery may itself require supervision near people or obstacles.

This import samples two fact blocks and does not independently reproduce the data, proofs, code, or all inherited interpretations.

## Source check

Checked ^f1 and ^f2; other draft fact blocks are omitted. Bibliography follows the registered work where an identifier exists.

