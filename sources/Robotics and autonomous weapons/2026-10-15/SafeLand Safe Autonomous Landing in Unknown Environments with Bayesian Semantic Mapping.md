---
type: "source"
kind: "paper"
title: "SafeLand: Safe Autonomous Landing in Unknown Environments with Bayesian Semantic Mapping"
author: ["Gross, Markus","Greiner, Andreas","Matha, Sai Bharadhwaj","Soest, Felix","Cremers, Daniel","Meeß, Henri"]
issued: "2026-03-18"
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.17430"
arxiv: "2603.17430"
accessed: "2026-10-15"
license: "CC BY-NC-SA 4.0"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SafeLand: Safe Autonomous Landing in Unknown Environments with Bayesian Semantic Mapping

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Fraunhofer IVI Autonomous Aerial Systems; TU Munich Computer Vision Group; Munich Center for Machine Learning

## Facts

- Of 60 field landings, 57 completed and three aborted due to transient Pixhawk–Jetson communication issues; source attributes those issues as independent of method, which is its own assessment. Source text: "safely aborted" (§IV-B, Field Experiments, Results). source edition 2026-03-18; original documented statement; checked 2026-10-15. ^c2i-20261015-160-f1
- Authors report every human in the landing zone detected; the paragraph supplies no human-encounter denominator or independent annotation protocol. Source text: "no false negatives" (§IV-B, Field Experiments, Results). source edition 2026-03-18; original documented statement; checked 2026-10-15. ^c2i-20261015-160-f2

## Views

Authors claim robust landing and superior response latency. Field testing supports feasibility; safety assurances exceed what sixty flights and selective comparisons establish. ^c2i-20261015-160-v1

## Summary

Simulation supplies semantic ground truth, bypassing learned perception. Its 200 successful trials cannot validate field detector robustness. Two field false-person detections temporarily blocked landing.

The approach assumes planar ground and depends on pose estimation, GNSS/IMU and altitude sensing as well as imagery. A camera-plus-height description does not capture every dependency.

Baseline latency plots were digitized, then simulation and field measurements averaged. Different trials and hardware prevent causal comparison. Response latency ends at intervention triggering, not completion of safe motion. Persistent communication outages remain untested.

## Key numbers

- Of 60 field landings, 57 completed and three aborted due to transient Pixhawk–Jetson communication issues; source attributes those issues as independent of method, which is its own assessment. (§IV-B, Field Experiments, Results).

## Methods and limits

Dot reading record: Read v1 text/tables; figures, code and cited baseline uninspected. Fraunhofer/TUM/MCML developer preprint; funding unstated. Limited field exposure.

Read draft and targeted primary-source passages around two quoted facts; no code execution, figure inspection or independent replication. Searched all sources and vault 10 sources by title, canonical URL and identifiers; no duplicate found. No matching inbox-done filename found.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Also spot-checked f3: §III-F explicitly commits to landing 'without making further decisions' below 2m, citing reduced low-altitude segmentation reliability. Preserve this limit when interpreting no-false-negative claim.

The dot draft reported this broader reading scope: Read v1 text/tables; figures, code and cited baseline uninspected. Fraunhofer/TUM/MCML developer preprint; funding unstated. Limited field exposure.

## Versions and access

- https://arxiv.org/abs/2603.17430
- https://arxiv.org/html/2603.17430v1

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot 2026-10-15/SafeLand - Field Landing Success Does Not Establish Continuous Human Detection.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- Of sixty field flights, 57 landed; three were “safely aborted” following onboard communications problems (§IV.B). Failures remain relevant to reliability. As of 2026-03-18; original source statement. ^c2imp20261015-116-f1

- Authors report “no false negatives” for people (§IV.B), but do not give an encounter-level denominator or independent annotation protocol. As of 2026-03-18; original source statement. ^c2imp20261015-116-f2

### Source check

Primary passage checks completed for the two Facts below.  Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

### Versions and access

- https://arxiv.org/abs/2603.17430
- https://arxiv.org/html/2603.17430v1
- https://arxiv.org/html/2603.17430
