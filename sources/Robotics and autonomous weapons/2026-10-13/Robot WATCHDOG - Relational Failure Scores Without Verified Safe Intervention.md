---
type: "source"
kind: "paper"
title: "Robot-WATCHDOG : failure detection through object-centric graph representation"
author: ["Rolland, Quentin","de Chamisso, Fabrice Mayran","Mouret, Jean-Baptiste"]
issued: "2026-10-09"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.13403"
arxiv: "2610.13403"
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

# Robot-WATCHDOG : failure detection through object-centric graph representation

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. Editions/copies: [arXiv edition](http://arxiv.org/abs/2610.13403); [arXiv edition](https://arxiv.org/html/2610.13403).

**Who is behind it.** Detector developers; affiliations and funding not audited.

## Facts

- Four rigid-object BotFails tasks are retained. Exact excerpt: "Tasks involving deformable or fluid interactions are excluded" ([Section4.1,BotFails](https://arxiv.org/html/2610.13403)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Calibrated TPC MCC is 0.675 on BotFails and 0.641 on Watchdog, averaged over tasks, seeds and alpha in [0.80,0.95]. Exact excerpt: "averaged over 10 seeds" ([AppendixB.5;Figure5/Section4.4.1](https://arxiv.org/html/2610.13403)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Authors: object relationships reveal otherwise missed execution failures. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: detector metrics alone do not prove deployment safety. This is an importer inference. ^v2

## Summary

Robot-WATCHDOG represents objects and their temporal relationships as a basis for execution-failure detection. It retains four rigid, distinguishable-object tasks from BotFails and excludes fluid or deformable interactions that violate its abstraction. Its TPC score reports calibrated MCC of 0.675 on BotFails and 0.641 on the new Watchdog dataset. These averages span tasks, ten seeds and selected tolerance settings. Seeds redraw demonstration partitions and calibration rather than independent deployments. The conformal method uses an uncorrected empirical quantile, so the authors treat coverage as approximate. Reported tracking-plus-TPC latency is 29.72 milliseconds on an RTX 3090, apart from initialization.

The mechanism seeks relational deviations that absolute motion or image differences can miss, while relying on persistent object identities and successful tracking. Severe occlusion, missed detection or identity switching can propagate errors into the anomaly score. The inferential target is detection performance on recorded compatible tasks, not successful avoidance of physical harm after an alert. Compute latency makes an online implementation plausible but cannot establish a safe-stop controller, reliable recovery or acceptable operational false-alarm burden. It should also distinguish sensitivity to demonstration/calibration choices from uncertainty across deployments and keep the approximate-coverage qualification attached to conformal claims.

## Key numbers

- Calibrated TPC MCC is 0.675 on BotFails and 0.641 on Watchdog, averaged over tasks, seeds and alpha in [0.80,0.95]. (AppendixB.5;Figure5/Section4.4.1; see Facts.)

## Methods and limits

Recorded datasets, object graphs, seed resampling and approximate conformal calibration.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.
