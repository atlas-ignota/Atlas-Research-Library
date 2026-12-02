---
type: "source"
kind: "paper"
title: "Not to Break, but to Attest: Adversarial Probes for Privacy-Preserving LLM Verification"
author: ["Wilding, Cameron","Shaker, Mina","Ganji, Fatemeh"]
issued: "2026-08-28"
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.27954"
arxiv: "2608.27954"
accessed: "2026-10-16"
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2608.27954v2"
---

# Not to Break, but to Attest: Adversarial Probes for Privacy-Preserving LLM Verification

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2608.27954v2). Scope: v2 byline/license, registry history, §2 threat/trust scope, §4.4 modification choice, §6 limitations and acknowledgments. Also read conclusion/interpretation passages cited in Views. Read revision: 2026-08-31.

## Who is behind it

WPI researchers evaluate their framework; NSF, Longview Philanthropy and SFF support acknowledged.

## Facts

- The witness-generation pipeline is "assumed to operate faithfully" (§2; original v2 assumptions, 2026-08-31). ^f1
- LoRA alone produced "only subtle logit drift"; the main experiments add Gaussian perturbation so changes are broad enough for probes (§4.4; original v2 methods, 2026-08-31). ^f2

## Views

- Wilding et al. propose repeat audits but explicitly exclude adaptive probe-selection resistance (§6); no calibrated confidence stated. ^v1

## Summary

The preprint investigates change audits with probes and private proofs. Main modifications were broadened after LoRA alone produced weak drift; witness generation remains trusted. Adaptive resistance and implementation correctness were not validated in this import.

## Key numbers

No numerical detection rate independently checked.

## Methods and limits

Selected v2 passages only; no numerical detection-rate check or implementation audit. Evaluation uses two small models and fixed perturbations (§6).
