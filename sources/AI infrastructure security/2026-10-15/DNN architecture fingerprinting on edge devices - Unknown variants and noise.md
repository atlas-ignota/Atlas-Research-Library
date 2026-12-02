---
type: "source"
kind: "paper"
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
title: "DNN Model Architecture Fingerprinting Attack on CPU-GPU Edge Devices"
author: ["Patwari, Kartik","Hafiz, Syed Mahbub","Wang, Han","Homayoun, Houman","Shafiq, Zubair","Chuah, Chen-Nee"]
issued: "2022-06"
publisher: "2022 IEEE 7th European Symposium on Security and Privacy (EuroS&P)"
link: "https://doi.org/10.1109/EuroSP53844.2022.00029"
doi: "10.1109/eurosp53844.2022.00029"
tier: 2
bib: "verified"
retracted: false
---

# DNN Model Architecture Fingerprinting Attack on CPU-GPU Edge Devices

## Provenance
Read [author-hosted proceedings PDF](https://web.cs.ucdavis.edu/~zubair/files/dnn-fingerprinting-eurosp2022.pdf), methods, §§5.1–5.7 and conclusion. DOI bibliography matched. Found by following system-telemetry fingerprinting citations.

## Who is behind it
UC Davis researchers evaluate a user-space side channel on Jetson devices, supported partly by the Robert N. Noyce Trust (acknowledgments). Architecture-family leakage and stronger adversarial examples motivate their work; it is not an operational cloud-enforcement study.

## Facts

- The pipeline includes model loading and "single-batch inference" (§5.1.2, p.344), while unprivileged tegrastats records RAM/CPU/GPU traces. As of 2022 proceedings; original method on shared-memory Jetson devices. ^f1
- Held-out variants of represented families reach "87.2%" with all features (§5.4, p.345). Original evaluation, same edition. This is neither arbitrary unknown-family identification nor exact-checkpoint recognition. ^f2
- A concurrent AES workload over 100 MB reduces seen/unseen-variant family accuracy to 16.9%/21.4%. Anchor: "16.9%" (Table 3, p.347). Original noise experiment; authors also report substantial interference with useful inference. ^f3
- The authors leave an "open-world scenario" to future work (conclusion, p.350). Original explicit scope limit, same edition. ^f4

## Views

- Patwari and colleagues propose adding resource noise or restricting telemetry access, with a security/performance trade-off (§6). Their portability claim means constructing a device-specific classifier, not transferring an unchanged classifier between hardware platforms. ^v1

## Summary
RAM footprint patterns do most of the work in this low-cost family classifier. It recognizes unseen variants when the backbone family is represented in training, a useful but restricted generalization result. Model/data loading contributes to its observable pipeline, so the result is not automatically a fingerprint of steady-state resident inference.

The noise evaluation is particularly relevant to an uncooperative tenant. Background memory stress can substantially degrade the clean-reference detector, but the most disruptive case also slows inference. No experiment optimizes evasion per unit of useful task completion.

## Key numbers

- All-feature unseen-variant accuracy: 87.2% (f2); RAM+CPU reaches 89.8% in the conclusion's feature-specific comparison.
- 100 MB AES background: 16.9% seen and 21.4% unseen-variant accuracy (f3).

## Methods and limits

Jetson Nano/NX/TX2 integrated shared-memory systems, not discrete H100 instances. The requested 1 ms polling interval achieves about 1.6 ms (§5.1.3). Portability uses retraining for each device (§5.5). No CC-On, variable batching, adaptive padding or semantic-task detection trial.
