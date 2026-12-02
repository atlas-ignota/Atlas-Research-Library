---
type: source
kind: paper
title: "MagTracer: Detecting GPU Cryptojacking Attacks via Magnetic Leakage Signals"
author: ["Xiao, Rui","Li, Tianyu","Ramesh, Soundarya","Han, Jun","Han, Jinsong"]
issued: "2023-10-02"
publisher: "Proceedings of the 29th Annual International Conference on Mobile Computing and Networking"
link: "http://dx.doi.org/10.1145/3570361.3613283"
doi: "10.1145/3570361.3613283"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://ruixiao24.github.io/files/magtracer-mobicom23.pdf"
imported-from: "inbox/dot escher 2026-10-15/MagTracer - Device Transfer Limits Physical Workload Detection.md"
---

# MagTracer: Detecting GPU Cryptojacking Attacks via Magnetic Leakage Signals

## Provenance

Candidate from dot escher 2026-10-15/MagTracer - Device Transfer Limits Physical Workload Detection.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 2 quoted factual claims checked in primary text. Reading scope: Primary author PDF title/byline/copyright notice, §§6.1–6.2, 6.4.6, 6.4.8 and §7. Bibliographic issuance 2023-10-02 identifies the registered edition; checked passages refer to the edition dated 2023 above. The author PDF says redistribution "requires prior specific permission and/or a fee" (p.1); full-text reproduction is unavailable.

Read text: [primary edition](https://ruixiao24.github.io/files/magtracer-mobicom23.pdf). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

Zhejiang, NUS and Yonsei researchers evaluating their prototype.

## Facts

- Across 14 GPU models the data contain 18,998 mining and 57,820 other traces; 70% from each GPU train the classifier. Average TPR is 98.6%, with FPR below 0.69% per GPU. "70% of collected traces from each GPU" (§§6.1–6.2; PDF text lines 497–502). As of 2023. Original study or issuing organization’s own account. Within-device trace splitting does not establish unseen-device transfer. ^f1

- Training on GTX1080 Ti and testing 13 other GPUs gives average TPR 83.3% and FPR 0.53%; RTX3070 reaches only 49% TPR. "TPR of 49%" (§6.4.8; text lines 762–765). As of 2023. Original study or issuing organization’s own account. Cross-device performance is weaker and heterogeneous. Concurrent intensive gaming/graphics also pushes TPR below 50% (§6.4.6). ^f2

## Views

- Xiao and colleagues envision extension to multi-GPU servers, reasoning from sensor range and physical proximity (§7); this remains a proposal. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

A physically separate magnetic sensor distinguishes mining from other GPU work in a controlled prototype. Strong within-device trace accuracy falls in cross-device and heavy concurrent-workload tests. Generated workload labels identify mining, rather than unauthorized use itself; the study does not evaluate AI computation detection or containment.

## Key numbers

- Across 14 GPU models the data contain 18,998 mining and 57,820 other traces; 70% from each GPU train the classifier. Average TPR is 98.6%, with FPR below 0.69% per GPU. (§§6.1–6.2; PDF text lines 497–502).
- Training on GTX1080 Ti and testing 13 other GPUs gives average TPR 83.3% and FPR 0.53%; RTX3070 reaches only 49% TPR. (§6.4.8; text lines 762–765).

## Methods and limits

Signal processing plus SVM classification using magnetic traces; 14 GPU models, within-device train/test split and separate cross-device test. A single-GPU host is evaluated; datacenter multi-GPU deployment is proposed (§7). Requires physical sensor placement. No AI-workload evasion or shutdown test.
