---
type: source
kind: paper
title: "Predictive Semantic Safety: From Visual Physical Reasoning to Safety-Critical Control"
author: ["Kim, Taekyung", "Fradi, Salem", "Dai, Yanning", "Ostaszewski, Mateusz", "Schmidhuber, Jürgen"]
issued: 2026-09-28
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.34356"
accessed: "2026-10-12"
tier: 2
arxiv: "2609.34356"
version-read: "v1"
license: "CC BY 4.0"
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Predictive Semantic Safety - Conditional Guarantees and Simulation Evidence.md"
csl-type: preprint
---

# Predictive Semantic Safety: From Visual Physical Reasoning to Safety-Critical Control

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Metadata, abstract, simulation setup/protocol and safety performance; proofs not independently certified.

**Who is behind it.** Michigan, KAUSTandIDSIA/USI/SUPSI researchers evaluate their architecture.

## Facts

- Study simulatesUnitreeGo 1 inMuJoCo, with 30 cases and 5 pose variants each. "We simulate a Unitree Go1 in MuJoCo" (V-A; V-B). As of 2026-09-28. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2609.34356v1). ^f1
- PSS is safe in 149/150 episodes; stopping qualifies even without reaching goal. "Stopping without collision counts as a safe outcome" (V-B; V-C). As of 2026-09-28. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2609.34356v1). ^f2

## Views

- Authors argue predicted future occupancy enables timely backup maneuvers that current-geometry filters miss. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2609.34356v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

PSS connects visual predictions of developing physical hazards to a controller that preserves a feasible backup maneuver. It usefully separates prediction coverage from the robot’s ability to respond. Neither alone establishes safety. The test is simulation: We simulate a Unitree Go1 in MuJoCo (§V-A). Thirty physical cases, five starting-pose variants each, produce 150 episodes per method (§V-B); variants are grouped by case for bootstrap intervals. No physical-robot validation is reported. PSS avoids collision in 149/150 episodes (99.3%), versus 43.3% for the current-geometry Backup CBF. Crucially, Stopping without collision counts as a safe outcome (§V-B). The headline is not a navigation-completion rate. Authors argue anticipating object motion lets a backup intervene before current geometry reveals danger. Moderate support from three selected hazard families and ablations. Generalizing to unknown objects, changed event distributions, physical perception/latency, or manipulation needs separate evidence. A 95% occupancy-coverage target is not a 95% accident-free deployment guarantee; the 99.3% empirical rate is another quantity. The draft analyst assesses that a useful positive example of explicitly bounded claims.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- 149/150 safe; 99.3% versus 43.3% baseline (V-C).
- 148/150 withoutmargin (V-C).

## Methods and limits

- Simulation; 150 episodes/method; collision avoidance differs from goal success; no physical validation.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts confirmed against primary passages read this session.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2609.34356) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2609.34356, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
