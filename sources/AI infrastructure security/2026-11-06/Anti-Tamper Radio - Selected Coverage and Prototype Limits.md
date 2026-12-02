---
type: source
kind: paper
title: "Anti-Tamper Radio: System-Level Tamper Detection for Computing Systems"
author:
  - Staat, Paul
  - Tobisch, Johannes
  - Zenger, Christian
  - Paar, Christof
issued: 2021-12-16
publisher: arXiv
link: http://arxiv.org/abs/2112.09014
arxiv: "2112.09014"
accessed: 2026-11-06
license: arXiv perpetual non-exclusive distribution licence; no additional prohibition or plain All rights reserved notice found in inspected PDF
tier: 2
areas:
  - AI infrastructure security
topics: ["Hardware supply-chain implants and component authentication"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Anti-Tamper Radio: System-Level Tamper Detection for Computing Systems

## Provenance

Original arXiv v1 (16 December 2021), found in the dot draft; downloaded PDF methods, results and deployment limits checked. Licence is the arXiv nonexclusive distribution licence; no further restrictive notice was located. No artifacts were run.

Read edition: [https://arxiv.org/pdf/2112.09014v1](https://arxiv.org/pdf/2112.09014v1).

## Who is behind it

Staat, Tobisch and Paar are at Max Planck Institute for Security and Privacy; Zenger at PHYSEC GmbH. DFG Excellence Strategy/CaSa support disclosed (Acknowledgements, PDF p.13). Authors evaluate their own prototype; commercial tamper-security affiliation is relevant.

## Facts

- The prototype monitors a running "Dell Poweredge 2850" with professional VNA and commodity UWB measurements. Of 636 prepared server-lid holes, only 170 permit needle insertion. (IV.B, PDF p.5). As of 2021-12-16; original author research/account. ^f1
- The ten-day test is restricted to the "sensitive region": 117 positions after exclusions, including two affected by airflow. These positions do not represent complete enclosure coverage. (V.D, PDF p.9 and footnote 7; IV.B, PDF p.5). As of 2021-12-16; original author research/account. ^f2
- A threshold selected for "zero false positives" on observed legitimate responses detects 114–116 of 117 locations with VNA and 90–108 with UWB, varying over time. These are location counts, not independent attack trials or a prospective false-alarm guarantee. (V.F, PDF p.10). As of 2021-12-16; original author research/account. ^f3
- Radio measurement equipment is "outside the protected enclosure". Measurements and movements are synchronized, and actual PCB signals are not intercepted; the authors say deployment must also protect the detector. (VI.A, PDF p.11). As of 2021-12-16; original author research/account. ^f4

## Views

- Staat and colleagues propose radio propagation as a system-level tamper sensor, while assigning coverage and detector protection to the system designer. Adaptive attacks, broader environmental conditions and deployment engineering remain work to do; the experiment does not demonstrate a protective response. ^v1

## Summary

Anti-Tamper Radio measures changes in radio propagation caused by physical intrusions into a computing enclosure. The paper begins with a controlled metal-box setup and then studies a working rack server, using a robot to insert a conductive needle while professional VNA and commodity UWB equipment measure channel changes. It is a prototype sensitivity study, rather than certification of an operational custody system.

The server experiment selects 117 sensitive positions from a larger set of prepared holes. Insensitive areas and two airflow-affected positions are excluded (PDF p.9). Under a threshold chosen to avoid false positives among observed legitimate responses, VNA detects 114–116 positions and UWB 90–108, with drift over the ten-day trial (PDF p.10). The denominator is locations tested, not independent adversarial attempts. Calibration and the restricted spatial region are central to interpreting those counts.

The measurements and needle movements are synchronized, the detector sits outside the protected enclosure, and the trial does not intercept real circuit signals (PDF p.11). The authors identify coverage, self-protection and environmental/adaptive attacks as deployment concerns. No tested zeroization, timely response or durable protection of model weights follows from these measurements.

## Key numbers

- 636 prepared holes; 170 insertable; 117 selected locations in the ten-day trial (PDF pp.5,9).
- VNA detects 114–116/117 and UWB 90–108/117 under an observed-zero-FP threshold (PDF p.10).

## Methods and limits

- Provisioning uses 300 legitimate responses; threshold selection is not prospective operating calibration.
- Selected positions, synchronized probing, external sensor equipment and untested adaptation/aging limit operational assurance.
