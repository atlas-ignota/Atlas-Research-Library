---
type: "source"
kind: "paper"
title: "Mission-Level Runtime Assurance Framework for Autonomous Driving"
author: ["Tsai, Chieh","Hariri, Salim"]
issued: "2026-06-05"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.06996"
arxiv: "2606.06996"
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

# Mission-Level Runtime Assurance Framework for Autonomous Driving

## Provenance

Imported from `dot 2026-10-14/Mission-Level Runtime Assurance - Detection Does Not Ensure Physical Recovery.md`. Two quoted fact blocks were checked against [arXiv v1, 5 June 2026; algorithm and experimental tables read.](https://arxiv.org/html/2606.06996v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Tsai and Hariri list University of Arizona affiliation.

Attribution of remaining failures to limited recovery authority is descriptive; the study does not intervene on controller quality to establish causation.

## Facts

- The main simulation comparison runs "108 mission-fault rollouts per method" using seeds 0–2 and three checkpoint layouts (§IV-A). Faults operate on high-level mission commands, rather than injected sensor or actuator failures. Original highway-env experiments, arXiv v1, 5 June 2026. ^f1

- Table III’s "Success" is 0.44 for the faulty planner without assurance and 0.73 for proposed RTAA; restricted-zone violations fall from 0.31 to 0.15, and the proposed method’s detection rate is 0.59, compared with 0.00 without assurance (§IV-B). Original simulation results, arXiv v1, 5 June 2026. ^f2

## Views

Attributed to Tsai, Chieh; Hariri, Salim. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors argue collision avoidance alone misses checkpoint and budget failures; successor prediction improves mission admissibility. Moderate evidence within this benchmark. Their attribution of residual failure primarily to recovery authority is plausible but descriptive, not a causal intervention on controller quality. Library inference: rejecting a command is not the same as preserving physical safety or mission recoverability. A separate 36-rollout DQN pilot supports interface compatibility, not broad learned-controller generalization. ^v1

## Summary

The proposed runtime-assurance framework extends local driving safety checks to mission requirements such as checkpoint completion, restricted regions and remaining time budget. It predicts successors of high-level commands and admits only those that remain in the joint platform and mission region. A fallback controller handles rejected commands. The evaluation uses highway-env with deliberately injected mission-command faults, multiple checkpoint layouts, randomized traffic and partial-recovery variants.

Across 108 rollouts per method, proposed RTAA raises mission success from 0.44 without assurance to 0.73 and lowers restricted-zone violations from 0.31 to 0.15. The corresponding mission-infeasibility detection rate is 0.59. Platform-oriented ORCA and Simplex baselines do not address the same mission conditions, which explains why their collision-oriented assurance cannot be read as mission assurance.

The paper also examines successor horizon, false rejection on nominal trajectories and a small learned-controller pilot. At horizon four, the nominal feasible-command rejection rate is 8%; this denominator does not describe operational field prevalence. The DQN pilot demonstrates interface compatibility in 36 rollouts per method, rather than broad learned-policy generalization.

Recovery remains incomplete. All 30 unsuccessful proposed-method episodes activate fallback without sufficient recovery; 24 also have platform-safety failures. The categories overlap. The work therefore illustrates why detecting or rejecting a bad command is distinct from preserving physical safety and recoverability. Its conclusion about recovery authority is plausible within the benchmark but not a causal evaluation of upgraded fallback control.

## Key numbers

- §IV-A and Table III: 108 rollouts per method; three seeds; three checkpoint layouts.
- Table III: success .44→.73; restricted-zone violations .31→.15; proposed-method detection .59.

## Methods and limits

- Simulation injects mission-command faults under identical schedules and benchmark conditions.
- No field, sensor or actuator-failure validation. False rejection uses nominal feasible commands; fallback categories overlap, and the DQN pilot is small.

## Source check

- This is an author-designed simulation benchmark with no field validation or independent replication.
