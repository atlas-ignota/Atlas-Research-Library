---
type: "source"
kind: "paper"
title: "HRDexDB: A 4D Dexterous Grasping Dataset Across Human and Multiple Robot Embodiments"
author: ["Lim, Jongbin","Ha, Taeyun","Cha, Seongho","Cho, Kanghyeon","Choi, Mingi","Jeon, Subin","Kim, Jisoo","Kim, Byungjun","Joo, Hanbyul"]
issued: "2026-04-16"
publisher: "arXiv"
link: "https://arxiv.org/abs/2604.14944v3"
arxiv: "2604.14944"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot hand and tactile-sensor evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# HRDexDB: A 4D Dexterous Grasping Dataset Across Human and Multiple Robot Embodiments

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: HRDexDB v3 HTML: dataset counts, contact-transfer real-test protocol and retrieval test; code/data/video not examined.

## Provenance
HRDexDB v3, checked against the exact October 6 revision rather than its smaller earlier edition.

## Who is behind it
Seoul National University/RLWRLD developers build and evaluate the dataset. Dataset and code were not independently inspected here.

## Facts
- HRDexDB includes "3, 215 grasping trials": 541 human demonstrations and 2,674 robot executions across four embodiments (§IV-A; v3 October 2026; original dataset). ^f1
- Physical contact-transfer tests use held-out human grasps of objects "seen during training", with sixty trials per hand and condition and a ten-second lift-and-hold endpoint (§V-A; original evaluation). ^f2

## Views
- The authors argue that human and robot grasp data can support cross-embodiment learning and downstream contact/retrieval applications. ^v1

## Summary
The revised HRDexDB paper expands a dataset linking human reference grasps with robot executions across several hand embodiments and adds downstream evaluations. Its reported trial count includes both successful human demonstrations and successful or failed robot attempts, so the total is not a count of independently acquired robot skills. The inspected contact-transfer evaluation makes a specific form of generalization claim: new human grasps are supplied for objects already represented in training. A common optimizer then uses either human contact maps or transferred maps, and the physical endpoint is lifting and holding the object. This is relevant evidence for a component of grasp generation, but it should not be generalized to arbitrary unseen objects or force-aware manipulation. The paper also reports a separate retrieval application using unseen objects. That experiment has a different data split and endpoint, so its result should not be merged with the contact-transfer comparison. Practical transfer still depends on embodiment-specific mapping, object reconstruction and execution hardware. The current audit confirms the expanded dataset and the seen-object boundary of the physical contact-transfer test; it does not independently validate pose reconstruction, annotation accuracy, released assets or performance under new environmental conditions. Future comparisons should preserve the exact revision and report each downstream test separately.

## Key numbers
- 3,215 trials: 541 human and 2,674 robot (§IV-A; f1).
- Sixty trials per hand/condition; ten-second hold (§V-A; f2).

## Methods and limits
Developer dataset/evaluation; distinct splits and endpoints across applications; no independent asset or replication audit.
