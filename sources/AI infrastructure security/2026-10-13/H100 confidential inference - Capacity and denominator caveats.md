---
type: "source"
kind: "paper"
title: "Benchmarking Confidential GPU Inference on NVIDIA H100 under Intel TDX"
author: ["Wang, Wei","Waqas, Abdul Hyee","Smith, Burns"]
issued: "2026-05-20"
publisher: "arXiv"
link: "https://arxiv.org/abs/2607.19353"
arxiv: "2607.19353"
license: "arXiv.org perpetual non-exclusive license"
bib: "page"
accessed: "2026-10-13"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference", "AI inference cost and energy"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Benchmarking Confidential GPU Inference on NVIDIA H100 under Intel TDX

**Provenance.** Version 1 setup, metric definitions and results tables read. Landing/HTML pages give May 20 submission despite the July-form arXiv ID; this discrepancy remains unresolved. Bib helper returned HTTP 429.

**Who is behind it.** Authors list Anonym/Mozilla; a single-cloud-host benchmark, without an independent security audit.

## Facts

- The benchmark uses one H100 a3-highgpu-1g and has "Secure Boot" set to "Disabled" (§3.1, Table 1). As of displayed v1 date; original configuration. ^f1
- Global throughput is 1,458.65→1,239.26 tok/s and 993.80→820.31 tok/s (Table 2, "Global throughput"). The reported gaps 17.7%/21.1% divide by CC throughput (§3.3); losses relative to Non-CC are approximately 15.04%/17.46%, calculated here. Same date; original measurements plus labelled reader calculation. ^f2
- Qwen's CC saturation appears near concurrency 32 versus Non-CC 40 (§6.2, "saturation knee"). Same date; original observation. ^f3

## Views

- The authors recommend sizing for the saturation point, not a single overhead percentage (§6). No attestation-generation cost is measured. ^v1

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2607.19353) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.
