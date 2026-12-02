---
type: "source"
kind: "paper"
title: "AttestLLM: Efficient Attestation Framework for Billion-scale On-device LLMs"
author: ["Zhang, Ruisi","Zhao, Yifei","Javidnia, Neusha","Zheng, Mengxin","Koushanfar, Farinaz"]
issued: "2025-09-08"
publisher: "arXiv"
link: "https://arxiv.org/abs/2509.06326"
arxiv: "2509.06326"
accessed: "2026-10-16"
license: "CC BY 4.0"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2509.06326v2"
---

# AttestLLM: Efficient Attestation Framework for Billion-scale On-device LLMs

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://arxiv.org/html/2509.06326v2). Scope: v2 title/byline/license, registry history, §3 assumptions, §§5–5.1 setup and overhead. Also read conclusion/interpretation passages cited in Views. Read revision: 2026-02-23.

## Who is behind it

UC San Diego and UCF authors evaluate their own design. Funding not identified in checked passages.

## Facts

- Authors report mean per-token latency overhead of "9.3% (INT4) and 8.3% (INT8)" versus pure REE inference (§5.1; original v2 results, 2026-02-23). ^f1
- The threat model states "OS) is trusted" and excludes adversarial manipulation of the device TEE (§3; original assumptions, 2026-02-23). ^f2

## Views

- Zhang et al. argue layered watermarking and TEE co-design make on-device authorization efficient (§6); no calibrated confidence stated. ^v1

## Reading limits

Table 1, tampered-layer findings, and architectural resistance claims were not independently checked here.
