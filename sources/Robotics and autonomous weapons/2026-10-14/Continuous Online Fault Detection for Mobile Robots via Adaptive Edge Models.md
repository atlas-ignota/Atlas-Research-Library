---
type: source
kind: paper
title: "Continuous Online Fault Detection for Mobile Robots via Adaptive Edge Models"
author: ["Levy, Jordan","Verstaevel, Nicolas","Talon, Vincent","Gaudou, Benoit"]
issued: 2026-09-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.29194"
arxiv: "2609.29194"
accessed: 2026-10-14
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Continuous Online Fault Detection for Mobile Robots via Adaptive Edge Models

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read full main text and tables. Industry–academic preprint, supported by Soben/ANRT; implementation authors evaluate their own method. Code untested.

## Who is behind it

IRIT/Toulouse and TwinswHeel/Soben researchers; Soben and ANRT funding disclosed.

## Facts

- Evaluation “sequentially replaying the physical fault datasets” follows seven training missions and two missions per induced fault, rather than prospective adaptive deployment. Sections V-C1–2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Online learning receives “ground-truth feedback”; adaptive VUS-PR reaches 0.75 versus static student's 0.35 and teacher's 0.26. Section V-C2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Proposed operating thresholds still require 1,224–1,833 interventions and initially “a multitude of operator feedback”, with no demonstrated human labeling accuracy or response time. Section V-C2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- Table I's “Mean over 10 runs”: 4.30ms inference, 4.50ms 99th percentile, approximately 546MB memory; Table II separately reports 12.08ms updates with 2,000 kernels. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors favor uncertainty-triggered adaptation; credible limited fault-dataset evidence, not validated operator workload or long-term reliability. Their hard-real-time language exceeds finite percentile measurements. ^v1

## Summary

The method distills an expensive time-series teacher into a CPU student that can adapt through recursive least squares. Synthetic anomalies expand the initial training set, and uncertainty determines when to request new labels. Edge benchmarks show substantially lower student latency with a shortened observation window. The robot evaluation records nominal missions and deliberately induced power, loading and GNSS faults, then replays those datasets sequentially with known labels. Adaptation improves detection metrics relative to static baselines under this controlled replay. The proposed labeling strategy reduces requests relative to random feedback but still requires many interventions during warm-up. The paper does not establish how quickly or accurately real operators could provide those labels. Teacher-competent benchmark filtering, a small induced-fault repertoire and finite timing samples constrain generalization. These results address detector efficiency and adaptation, while stopping behavior and sustained oversight remain unvalidated.

## Key numbers

- V-C2 VUS-PR:.75/.35/.26; interventions1224–1833.
- TableI mean4.30ms; 99th4.50ms.

## Methods and limits

- Ground-truth replay; no actual operator study.

Draft’s additional limits: Teacher-competent benchmark subsets were selected. Three induced fault classes and replayed labels do not establish safe stopping, false-alarm burden under normal operations, delayed/noisy human feedback, or long-term forgetting resistance.

## Source check — 2026-10-14

- f1: verified (Section V-C2). Exact quotation and its immediate context hold. [Primary passage](https://arxiv.org/html/2609.29194v1).
- f2: verified (Section V-C2). Adaptive .75 versus static .35 and teacher .26. [Primary passage](https://arxiv.org/html/2609.29194v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2609.29194).
- [Source edition / access route](https://arxiv.org/html/2609.29194v1).
