---
type: "source"
kind: "paper"
title: "Increasing the Cost of Model Extraction with Calibrated Proof of Work"
author: ["Dziedzic, Adam","Kaleem, Muhammad Ahmad","Lu, Yu Shen","Papernot, Nicolas"]
issued: "2022-01-23"
publisher: "arXiv"
link: "https://arxiv.org/abs/2201.09243"
original: "https://arxiv.org/html/2201.09243v3"
arxiv: "2201.09243"
doi: "10.48550/arXiv.2201.09243"
version-date: "2022-12-12"
accessed: "2026-10-15"
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://arxiv.org/html/2201.09243v3"
---

# Increasing the Cost of Model Extraction with Calibrated Proof of Work

**Provenance.** Imported from Escher’s dot draft (Increasing the Cost of Model Extraction with Calibrated Proof of Work.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2201.09243v3); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Toronto/Vector and Stanford security researchers evaluate their own defense; Microsoft and Intel are among disclosed funders.

## Facts

- Outputs remain unchanged: "server releases original predictions" (§3). SVHN inference-plus-privacy-cost computation took 2.167 seconds/64 samples versus 0.250 for inference alone (Table 5). As of 2026-10-15; original source account/analysis. ^f1
- Low-cost extraction remains: CIFAR10 MixMatch achieved 91.7% accuracy with querying time rising from 131.8 to 163 seconds (Table 2); authors emphasize "access to in-distribution data combined with semi-supervised learning" (§4.3). As of 2026-10-15; original source account/analysis. ^f2

## Views

Authors propose compute-gating as deterrence without answer distortion; reported large slowdowns are attack-dependent, not prevention. ^v1

## Summary

The defense gates unchanged model predictions behind proof-of-work puzzles whose difficulty reflects an estimate of information revealed by queries. Image-classifier experiments show attack-dependent slowdowns, including inexpensive high-accuracy MixMatch extraction, while pricing computation and unevaluated account-splitting mitigations prevent treating the headline multiplier as a total-cost guarantee.

## Key numbers

Table 5: 64 SVHN samples take 2.167 s for inference plus privacy pricing, versus 0.250 s for inference alone. Table 2: CIFAR10 MixMatch accuracy 91.7%, querying time 131.8 → 163 s.

## Methods and limits

Evaluations use image classifiers and random in-distribution benign queries. PATE supplies a pricing proxy, not privacy-protected released outputs. Account-splitting mitigation is proposed but unevaluated (§4.4). The headline ≤2× benign PoW overhead is not an overall bound relative to bare inference; hardware and energy costs matter.

## Dot Escher import — 2026-10-15 — codex-1 — gpt-6 — Increasing the Cost of Model Extraction with Calibrated Proof of Work

### Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json.

V3 main text and Appendices A–E read; experiments not rerun.

### Who is behind it

Toronto/Vector and Stanford security researchers evaluate their own defense; Microsoft and Intel are among disclosed funders.

### Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Outputs remain unchanged: "server releases original predictions" (§3). SVHN inference-plus-privacy-cost computation took 2.167 seconds/64 samples versus 0.250 for inference alone (Table 5). ^c1-imp-38-f1

- Low-cost extraction remains: CIFAR10 MixMatch achieved 91.7% accuracy with querying time rising from 131.8 to 163 seconds (Table 2); authors emphasize "access to in-distribution data combined with semi-supervised learning" (§4.3). ^c1-imp-38-f2

### Views

Authors propose compute-gating as deterrence without answer distortion; reported large slowdowns are attack-dependent, not prevention. ^c1-imp-38-v1

### Summary, methods and limits

Evaluations use image classifiers and random in-distribution benign queries. PATE supplies a pricing proxy, not privacy-protected released outputs. Account-splitting mitigation is proposed but unevaluated (§4.4). The headline ≤2× benign PoW overhead is not an overall bound relative to bare inference; hardware and energy costs matter.

### Methods and limits

The importer sampled two quoted facts and their surrounding text; it did not rerun experiments, inspect private evidence, or independently verify the remaining draft details.

### Bibliography verification

Matching 2201.09243v3 resolved with bib: verified; title and work identity checked. Read edition: https://arxiv.org/html/2201.09243v3.
