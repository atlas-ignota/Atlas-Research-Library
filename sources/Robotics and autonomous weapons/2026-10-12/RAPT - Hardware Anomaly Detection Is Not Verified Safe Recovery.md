---
type: source
kind: paper
title: "RAPT: Model-Predictive Out-of-Distribution Detection and Failure Diagnosis for Sim-to-Real Humanoid Deployment"
author: ["Munn, Humphrey", "Tidd, Brendan", "Bohm, Peter", "Gallagher, Marcus", "Howard, David"]
issued: 2026-02-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.01515"
accessed: "2026-10-12"
tier: 2
arxiv: "2602.01515"
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies","Learned humanoid safety monitors and fallback validation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY 4.0"

imported-from: "dot 2026-10-12/RAPT - Hardware Anomaly Detection Is Not Verified Safe Recovery.md"
csl-type: preprint
---

# RAPT: Model-Predictive Out-of-Distribution Detection and Failure Diagnosis for Sim-to-Real Humanoid Deployment

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Metadata/abstract, hardware protocol, Table2/results and limitations; supplement not read.

**Who is behind it.** University of Queensland/CSIRO researchers; self-evaluation of their monitor.

## Facts

- One Unitree G1 hardware evaluation uses 15 nominal and 63 anomalous runs, with three 1-minute calibration runs. "15 nominal and 63 anomalous" (§4.3). As of 2026-07-21. original [Source](https://arxiv.org/html/2602.01515v2). ^f1
- RAPT+Range detects56/63 anomalies and falsely flags1/15 nominal runs:88.9% TPR and 6.7% episode FPR. "6.7% episode-level FPR" (§5.3; Table2). As of 2026-07-21. original [Source](https://arxiv.org/html/2602.01515v2). ^f2

## Views

- Authors describe RAPT as detection/debugging support without synthesized safe controls or constraint guarantees. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2602.01515v2). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

RAPT models nominal execution and identifies predictive deviations during humanoid-policy deployment. It supplies localized diagnostic evidence and can trigger predefined responses, with semantic diagnosis performed afterward. The hardware study is small, controlled and conducted on one platform. Its nominal trials vary in duration, so the observed episode false-positive proportion is not an hourly rate. The strongest hardware result includes an auxiliary range detector, differing from the model alone. Simulation's low false-positive operating point must remain separate from hardware results. The authors explicitly distinguish monitoring from guaranteed-safe control. This supports anomaly detection as an assurance component while leaving intervention safety and field reliability unestablished.

The supplied draft additionally reports that adding a range detector improves hardware detections relative to the model alone without changing the observed nominal false alarm. Semantic diagnosis uses a selected set of complete, detected failure logs, so its accuracy is not an end-to-end rate across all anomalies. The language model diagnoses after an incident rather than controlling the robot online. Processing latency is also different from elapsed time before deviation crosses a threshold. Those additional configurations and selected-log outcomes were not all rechecked here. Fifteen nominal trials cannot establish extremely rare false alarms, and predefined falling, stopping or recovery responses may themselves be hazardous in particular surroundings.

## Key numbers

- 15 nominal/63 anomalous; 56TP; 1FP.

## Methods and limits

- Short-term single-platform trials; hybrid detector; unequal episode durations.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts verified in primary text.
- No supplementary GPT diagnosis/configuration details checked; template acknowledgments do not establish acceptance.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2602.01515) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2602.01515, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
