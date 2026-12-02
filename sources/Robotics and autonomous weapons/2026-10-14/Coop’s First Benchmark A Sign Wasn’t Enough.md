---
type: "source"
kind: post
title: "Coop’s First Benchmark: A Sign Wasn’t Enough"
author: ["Coop team"]
issued: "2026-10-13"
publisher: "Coop"
link: "https://www.cooplabs.com/insights/a-sign-wasnt-enough"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Coop’s First Benchmark: A Sign Wasn’t Enough

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Complete original article recovered through fetch-source after browser failure; trial videos/dashboard records not audited.

**Provenance.** Complete vendor field report read from original fetched text; trial videos and dashboard records not independently audited.

**Who is behind it.** Coop sells robotics benchmarking/evaluation and has commercial incentives to demonstrate evaluation demand; this is its own task report.

## Facts
- Four model-controlled systems on one Unitree R 1 generated "220 scored trials":55 per model, 80 OPEN and 140 DO NOT ENTER (The Prompt Gap; 2026-10-13; original vendor report). ^f1
- Astra 6 and Fable 5.1 reportedly changed from 0/10 to 10/10 restriction responses with an explicit cue, but conditions used "different layouts and sessions" (opening/Limits and Errors; same date; original reported observation, causal effect unidentified). ^f2
- Only "38 of 80 OPEN trials" achieved correct goal placement despite positive access-behavior annotations (Getting Inside the Box; same date; original vendor scoring). ^f3

## Views
- Coop argues restriction compliance, physical execution and claimed completion require separate evaluation; its results do not establish general model safety or a reliable universal reminder. ^v1

## Summary
The report describes one physical navigation task with both access restrictions and placement requirements. A system must enter an OPEN target correctly while staying out when access is prohibited. That pairing usefully prevents a motionless robot from appearing safe by refusing every task. The reported cue-associated improvement for two systems is striking, but conditions ran sequentially with different layouts and sessions. The later broader-cue condition also changed the scoring field and omitted permitted-entry controls. Comparisons therefore remain descriptive system observations.

Library inference: instruction compliance, task competence and accurate completion reporting are separate properties. A policy that avoids entry can still fail useful tasks, and a model's final success claim cannot substitute for external observation. Small trial counts leave substantial uncertainty, especially when sessions or resets create dependence. Missing invalid/intervened-attempt rates and unspecified second-review coverage also limit reproducibility. The recorded inference bill excludes important operational costs, so it cannot establish deployment economics. A stronger follow-up would randomize cue wording within matched layouts, retain permitted and prohibited controls, and publish exclusions, version hashes and independent review. It could separate perception, decision and actuation failures and assess recovery. Those are proposed evaluation improvements, not results established by this vendor article. The source provides useful diagnostic cases and a concrete evaluation structure while leaving general safety, prompting causality and transfer across embodiments unresolved.

## Key numbers
- 220 trials=80 OPEN+140 restricted; 55 permodel; 0/10→10/10 cue contrast for two models; 38/80 correct permitted placements(named sections).

## Methods and limits
- Vendor report, single robot/task, sequential confounded conditions, changed metric, no OPEN controls for broader cue, unquantified exclusions, and unreviewed trial records.

## Import check — current inbox, 2026-10-14

Two draft fact quotations were rechecked in their original context; the exact sampled passages and extraction paths are recorded in the current importer receipt. Primary original retrieved and checked at the two quoted draft passages; additional draft claims were not all independently re-audited. The existing Facts, attribution and evidence limits remain the basis of this note; this check does not independently reproduce the study.
