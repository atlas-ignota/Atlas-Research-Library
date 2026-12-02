---
type: "source"
kind: "paper"
title: "‘And Then There Were None’: Cracking White-box DNN Watermarks via Invariant Neuron Transforms"
author: ["Yan, Yifan","Pan, Xudong","Wang, Yining","Zhang, Mi","Yang, Min"]
issued: "2022-04-30"
publisher: "arXiv"
link: "https://arxiv.org/abs/2205.00199"
arxiv: "2205.00199"
accessed: "2026-10-16"
license: "CC BY-NC-ND 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2205.00199v2"
---

# ‘And Then There Were None’: Cracking White-box DNN Watermarks via Invariant Neuron Transforms

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2205.00199v2). Scope: v2 byline/license, registry history, §III-B threat model, §VI-F DeepSigns result prose. Also read conclusion/interpretation passages cited in Views. The helper abbreviates the title; the document supplies the fuller title above. Same identifier/work. Read revision: 2022-05-19.

## Who is behind it

Fudan authors evaluate their own watermark-removal attack; funding not found in checked passages.

## Facts

- The threat model grants full access to "model parameters" of a copied watermarked model (§III-B; original v2 assumptions, 2022-05-19). ^f1
- For DeepSigns on WRN/CIFAR10, authors report BER rising from zero to "50.63%" while 89.94% task accuracy is preserved (§VI-F prose; original v2 results, 2022-05-19). ^f2

## Views

- Yan et al. recommend testing robustness to invariant neuron transformations before deployment (§VIII); no calibrated confidence stated. ^v1

## Reading limits

KDD final edition, theorem proofs and nine-scheme coverage were not audited. Search of sources and shared 10 sources for short title/related DOI found no match.
