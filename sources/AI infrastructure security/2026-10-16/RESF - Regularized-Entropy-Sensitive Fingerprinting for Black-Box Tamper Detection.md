---
type: "source"
kind: "paper"
title: "RESF: Regularized-Entropy-Sensitive Fingerprinting for Black-Box Tamper Detection of Large Language Models"
author: ["Hu, Pingyi","Bai, Xiaofan","Ma, Xiaojing","He, Chaoxiang","Zhang, Dongmei","Zhu, Bin Benjamin"]
issued: 2025
publisher: "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing"
link: "https://dx.doi.org/10.18653/v1/2025.emnlp-main.247"
doi: "10.18653/v1/2025.emnlp-main.247"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution", "Query-based model integrity and tamper detection"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://aclanthology.org/2025.emnlp-main.247.pdf"
---

# RESF: Regularized-Entropy-Sensitive Fingerprinting for Black-Box Tamper Detection of Large Language Models

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://aclanthology.org/2025.emnlp-main.247.pdf). Scope: Original ACL PDF byline/date, §3 threat model, §7.1 setup; ACL landing-page license. Also read conclusion/interpretation passages cited in Views.

## Who is behind it

HUST, Shanghai Jiao Tong and Microsoft authors evaluate their own method; funding unverified.

## Facts

- Fingerprint generation assumes weight/gradient access; API verification assumes a trusted "third party" storing and distributing fingerprints (§3, p. 4891; original November 2025 method). ^f1
- Each model receives "100 unique fingerprints"; the per-fingerprint query cap is 100, with ten evaluation repetitions (§7.1, p. 4895; original November 2025 setup). ^f2

## Views

- Hu et al. advocate sequential behavioral testing, while noting higher-temperature false alarms and recognizable probes (§§8–9); no calibrated confidence stated. ^v1

## Reading limits

Tables 1/7, detection-rate aggregation and mathematical propositions were not checked.
