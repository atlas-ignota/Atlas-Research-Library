---
type: "source"
kind: "paper"
title: "Fingerprinting Inference Systems of Large Language Models"
author: ["Wimbauer, Anna","Möller, Jonas","Imgrund, Erik","Rieck, Konrad"]
issued: "2026-05-28"
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.29979"
arxiv: "2605.29979"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2605.29979v1"
---

# Fingerprinting Inference Systems of Large Language Models

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2605.29979v1). Scope: v1 byline/license, §§3.3–4.2 configurations and deterministic/stochastic setup; funding. Also read conclusion/interpretation passages cited in Views.

## Who is behind it

BIFOLD/TU Berlin authors evaluate their method; ERC MALFOY and DFG CASA support.

## Facts

- The evaluation uses "30" supported configurations, a subset of the four-engine/six-backend/three-accelerator factorial (§4; original v1 setup, 2026-05-28). ^f1
- The authors describe deterministic perfect component classification as a "retrieval task" against known response patterns (§4.1; original v1 result, 2026-05-28). ^f2

## Views

- Wimbauer et al. regard serving-stack fingerprints as security-relevant information leakage (§8); no calibrated confidence stated. ^v1

## Reading limits

§3.3 requires enumerated candidate systems and runnable references; applicability to proprietary stacks is unestablished.
