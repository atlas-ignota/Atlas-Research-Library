---
type: "source"
kind: "paper"
title: "SOTER: Guarding Black-box Inference for General Neural Networks at the Edge"
author: ["Shen, Tianxiang","Qi, Ji","Jiang, Jianyu","Wang, Xian","Wen, Siyuan","Chen, Xusheng","Zhao, Shixiong","Wang, Sen","Chen, Li","Luo, Xiapu","Zhang, Fengwei","Cui, Heming"]
issued: "2022-07"
publisher: "USENIX Association"
container-title: "2022 USENIX Annual Technical Conference"
pages: "723–737"
link: "https://www.usenix.org/conference/atc22/presentation/shen"
original: "https://www.usenix.org/system/files/atc22-shen.pdf"
edition: "Published conference paper"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-2 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot escher 2026-10-16/SOTER - Guarding Black-box Inference for General Neural Networks at the Edge.md"
license: "USENIX ATC 2022 proceedings permission: noncommercial educational or research reproduction"
---

# SOTER: Guarding Black-box Inference for General Neural Networks at the Edge

## Provenance

Escher draft checked against published USENIX original, particularly §§6.3–6.4. Printed pagination differs from physical PDF because of conference cover. No code/proof audit or replication.

## Who is behind it

Researchers from HKU, Huawei, PolyU and SUSTech evaluate their own secure inference system. Publisher provides open proceedings; that is not a claim of independent security validation.

## Facts

- Synthetic substitute-training data "composes 10% of total training samples" (§6.3, printed p. 733/physical PDF p. 12). Original 2022 confidentiality experiments target VGG19 and Transformer, with substitute architectures specified separately. ^f1

- For 10,000 random parameter perturbations, "All attacks were successfully detected" (§6.4, printed p. 733/physical p. 12). Original 2022 experiment: 99.9% required fewer than ten fingerprints and zero false positives were observed. This is the tested attack suite, not universal adaptive detection. ^f2

## Views

- The authors propose Morph Then Restore and fingerprinting to protect confidentiality and integrity when offloading inference from SGX to an untrusted GPU. Broader security claims retain the stated hardware/provider assumptions. ^v1

## Summary

SOTER divides neural-network inference between an SGX-protected CPU and an untrusted GPU. It blinds associative operations and intermediate values, then restores outputs inside the enclave. Fingerprints challenge untrusted computation for tampering. Evaluation compares latency, retained accuracy and model-stealing outcomes with other partitioned or enclave systems.

The confidentiality experiments use two representative architectures and synthetic attack data totaling 10% of the original training samples. The integrity experiment detects every one of 10,000 random perturbations, mostly with fewer than ten fingerprints. This is a useful observed coverage result, bounded by the attack distribution and trusted components. It is not independently demonstrated detection against all adaptive strategies. Inference-output leakage is treated as complementary and needing other defenses. No semantic-security proof audit or production-wide validation was performed in this import.

## Key numbers

- 10% synthetic attack-data sample; 10,000 random perturbations, 99.9% under ten fingerprints, zero observed false positives (§§6.3–6.4).

## Methods and limits

SGX E3-1280 V6/colocated Nvidia 2080 Ti; trusted SGX hardware/firmware and provider. Side channels and output-based leakage need separate defenses.
