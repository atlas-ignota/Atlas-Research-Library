---
type: "source"
kind: "paper"
title: "Predictive Zonotope Reduction: Precise Runtime Monitoring under Uncertainty"
author: ["Krsmanovic, Vladimir","Kohn, Florian","Finkbeiner, Bernd","Simovic, Milan"]
issued: "2026-09-03"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.03699"
arxiv: "2609.03699"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Predictive Zonotope Reduction: Precise Runtime Monitoring under Uncertainty

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. Editions/copies: [arXiv edition](https://arxiv.org/html/2609.03699v1).

**Who is behind it.** CISPA, Technical University of Munich and beanTech authors.

## Facts

- The arm simulation runs at 10 Hz; monitoring computation is benchmarked on Raspberry Pi 5. Exact excerpt: "5-DoF MuJoCo robot arm" ([Section IV, evaluation setup](https://arxiv.org/html/2609.03699v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- At budget 150, median FPRs are Combastel 29.68%, Greedy 1.96%, and Vote3-Guarded 1.79%. Exact excerpt: "20 held-out traces" ([Table I caption](https://arxiv.org/html/2609.03699v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Authors: dynamic reducer selection improves monitoring precision. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: simulated alarm rates do not establish physical deployment safety. This is an importer inference. ^v2

## Summary

Predictive Zonotope Reduction treats the choice of uncertainty reducer as a sequential control problem. Instead of repeatedly using one fixed reducer, it selects among sound overapproximations according to the evolving monitor state. Predictive selection can consider upcoming inputs, and lightweight learned ranking policies and ensembles reduce computational cost. The evaluation simulates a five-degree-of-freedom MuJoCo arm at ten hertz while benchmarking monitoring computation on Raspberry Pi 5. Across twenty held-out traces at budget 150, median false-positive rates are 29.68 percent for the best fixed reducer, 1.96 percent for greedy switching and 1.79 percent for the guarded ensemble.

The mechanism improves the tightness of an uncertainty representation; it does not directly control the physical robot's motion. Soundness depends on reducers correctly overapproximating uncertainty and on the assumed measurement-error bounds. The inferential target is fewer monitor alarms relative to an unreduced reference under these conditions. The arm is simulated, so embedded computation should not be described as a physical-arm trial. Those guarantees still require checking whether sensor bounds, state estimation and the monitored specification represent deployment conditions. Real-time throughput and physical safety remain separate evidence questions.

## Key numbers

- The arm simulation runs at 10 Hz; monitoring computation is benchmarked on Raspberry Pi 5. (Section IV, evaluation setup; see Facts.)
- At budget 150, median FPRs are Combastel 29.68%, Greedy 1.96%, and Vote3-Guarded 1.79%. (Table I caption; see Facts.)

## Methods and limits

Held-out simulation traces; sound reduction selection and embedded timing.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. A subsequent helper retry verified the bibliography and retraction status. Its first-publication date is kept separate from the edition read in the cited passages.

- Call Table I quantities median FPR over20traces, not unspecified overall rate.
