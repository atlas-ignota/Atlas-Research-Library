---
type: "source"
kind: "paper"
title: "RAYA: Learning Where and When to Intervene for Robot Recovery"
author: ["Mahajan, Ishaan","Chen, Charles","Dümbgen, Frederike","Plancher, Brian"]
issued: "2026-09-18"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.21690"
arxiv: "2609.21690"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies","Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# RAYA: Learning Where and When to Intervene for Robot Recovery

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. Editions/copies: [arXiv edition](https://arxiv.org/html/2609.21690).

**Who is behind it.** Framework developers; affiliations and funding not audited.

## Facts

- 7,200 simulation episodes per controller across aerial and autonomous-vehicle benchmarks. Exact excerpt: "7,200 simulation episodes per controller" ([Abstract and Section IV-A](https://arxiv.org/html/2609.21690)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- RAYA finishes all ten missions; one motor-loss flight contacts the floor after 3.286 cycles, then recovers. Exact excerpt: "4/5 flights completed without contact" ([Section IV-C](https://arxiv.org/html/2609.21690)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Authors: recovery-aware control improves completion under disturbance. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: successful recovery can coexist with physical contact. This is an importer inference. ^v2

## Summary

RAYA combines a learned finite-horizon recoverability margin with an optimal controller and a bounded scheduler that can reduce selected task objectives when recovery becomes difficult. The underlying controller remains responsible for choosing actions subject to its hard constraints. Simulation spans 7,200 episodes per controller across quadrotor and autonomous-vehicle benchmarks. Hardware deploys the framework on a small Crazyflie quadrotor under wind with either aerodynamic mismatch or motor-command loss. Each controller receives five flights per condition. RAYA completes all ten six-cycle missions, but one motor-loss flight contacts the floor, recovers and finishes. Only four of five flights in that condition are contact-free.

The mechanism is to preserve control authority for recovery by allowing some task tracking to yield before the system loses recoverability. Its inferential target is mission completion and survival under the specified disturbances, not unconditional collision avoidance. The floor-contact example is especially informative because it demonstrates that successful recovery and contact-free safety are different outcomes. Keeping existing optimization constraints does not independently certify the learned margin's predictions. Small hardware samples also limit claims about rare failures or disturbance distributions unlike those tested.

## Key numbers

- 7,200 simulation episodes per controller across aerial and autonomous-vehicle benchmarks. (Abstract and Section IV-A; see Facts.)
- RAYA finishes all ten missions; one motor-loss flight contacts the floor after 3.286 cycles, then recovers. (Section IV-C; see Facts.)

## Methods and limits

Simulation benchmarks and five hardware flights in each disturbance condition.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. A subsequent helper retry verified the bibliography and retraction status. Its first-publication date is kept separate from the edition read in the cited passages.
