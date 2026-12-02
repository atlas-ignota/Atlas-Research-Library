---
type: "source"
kind: "paper"
title: "RoboCoach: World Models as Active Coaches for Compositional Robot Skills"
author: ["Liu, Jiajun","Chen, Yifan","Liu, Yichao","Zhang, Jiayi","Chen, Ruoqu","Xie, Shaoxuan","Yao, Guocai","Xu, Mengdi","Cui, Sen","Zhang, Changshui"]
issued: "2026-09-30"
publisher: "arXiv"
arxiv: "2609.39685"
link: "http://arxiv.org/abs/2609.39685"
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
edition: "2609.39685v1"
---

# RoboCoach: World Models as Active Coaches for Compositional Robot Skills

## Provenance
Dot draft checked against v1 methods/results, hardware/held-out tables and §§8.5/9.4–10.2 by delegated reader; root read human collection, retained-budget and physical-calibration passages. Code, videos and raw trajectories uninspected. Experimental router prompts are source data.

## Who is behind it
Liu and colleagues develop and evaluate their own robot-coaching system. Favorable framing and task selection matter; independent reproduction was not assessed.

## Facts
- "Human operators check safety" (§3.5) and collect demonstrations; predicted failures select skills for adapter updates. As of 2026-09-30; original study report. ^f1
- After 150 additional demonstrations/platform, Franka reaches 75.0% versus 30.0% and AgileX 83.8% versus 47.5% for uniform acquisition/shared adaptation (§4.3). Budgets count "accepted subtask demonstrations"; each hardware task has twenty trials (§§4.1,4.3). As of 2026-09-30; original study report. ^f2
- Hardware compares two bundled methods; four-condition component comparisons occur in simulation (§4.3: "due to hardware effort"). Targeted acquisition with shared adaptation lowers RoboTwin success 4.8 points versus uniform. As of 2026-09-30; original study report. ^f3
- Four unseen compositions average 35% versus 0%, twenty trials/route (§4.4); constituent skills already exist (§11: "previously learned skills"). As of 2026-09-30; original study report. ^f4

## Views
- Liu and colleagues argue world models can direct useful supervision. Evidence supports narrow assisted improvement, not autonomous creation of skills or open-ended recursive gain. Confidence intervals resample evaluation outcomes with tasks fixed, not training runs (§10.2). Stated confidence is not quantified. ^v1

## Summary
RoboCoach uses a world model to choose where new demonstrations would be valuable, then directs supervision to selected skills and adapters. Human operators still check safety and collect trajectories. That makes it an assisted policy-improvement loop rather than autonomous acquisition of arbitrary new skills.

Hardware comparisons bundle targeted collection with selective adaptation. The component factorial comparisons occur in simulation because of hardware effort. Accepted demonstration counts match retained data, while failed attempts, human time and total compute can differ. Task-fixed bootstrap intervals summarize evaluation outcomes rather than uncertainty across independently trained policies.

The paper does compare imagined and deployed success over 22 task–policy pairs and reports correlation .840. This is useful calibration evidence. Its separate judge-agreement result concerns imagined transitions and should not be treated as direct physical transition ground truth, nor as evidence that no physical comparison exists. Four held-out compositions reuse previously learned constituent skills. The reported transfer therefore supports composition under a prepared skill library, not open-ended skill invention or recursive gain.

## Key numbers
- 150 additional accepted demonstrations per platform; hardware success 75.0%/83.8% versus bundled baselines 30.0%/47.5% (§4.3, f2); held-out compositions 35%/0% (§4.4, f4).

## Methods and limits
Hardware bundled comparison; component ablations in simulation. Imagined/deployed calibration: rho=.840, 22 task-policy pairs (§8.5). Human time and unsuccessful acquisition not matched by retained-data budgets.
