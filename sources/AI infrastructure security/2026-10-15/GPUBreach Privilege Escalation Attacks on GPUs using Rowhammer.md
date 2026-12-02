---
type: "source"
kind: "paper"
title: "GPUBreach: Privilege Escalation Attacks on GPUs using Rowhammer"
author: ["Lin, Chris S.","Yan, Yuqin","Ding, Guozhen","Qu, Joyce","Zhu, Joseph","Lie, David","Saileshwar, Gururaj"]
issued: "2026-05-05"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.03812"
doi: "10.1109/SP63933.2026.00177"
arxiv: "2605.03812"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# GPUBreach: Privilege Escalation Attacks on GPUs using Rowhammer

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Topic-gap scouting; v2 HTML assumptions, results, limitations, mitigation discussion and appendices D–E; supersedes v1.

**Who is behind it.** University of Toronto. Toronto hardware-security researchers; firsthand work; novelty incentives. S&P meta-review is assessment, not replication.

## Facts

- A6000, driver 580.95.05, CUDA12.8: 34 bit-flips in total across six banks, nine suitable for escalation . Source text: "34 bit-flips in total" (§VI-A, GPU Privilege Escalation via PTE Tampering). source edition 2026-05-05; original documented statement; checked 2026-10-15. ^c2i-20261015-123-f1
- Host escalation keeps IOMMU enabled but assumes recovery of KASLR offsets elsewhere ; ECC disabled and Unified Virtual Memory required . Source text: "KASLR offsets" (§VI-D, CPU-Side Privilege Escalation). source edition 2026-05-05; original documented statement; checked 2026-10-15. ^c2i-20261015-123-f2

## Views

- Lin and colleagues recommend treating GPU-originated driver input as untrusted (§VIII). Strong boundary diagnosis; proposed mitigation, not fleet validation. ^c2i-20261015-123-v1

## Summary

IOMMU restricts device access but does not validate driver-consumed data.

## Key numbers

- A6000, driver 580.95.05, CUDA12.8: 34 bit-flips in total across six banks, nine suitable for escalation . (§VI-A, GPU Privilege Escalation via PTE Tampering).

## Methods and limits

End-to-end physical compromise on one GPU; other-device simulations are narrower. Appendix D demonstrates model-memory acquisition, not frontier-checkpoint redeployment.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Suitable bit-flip locations are in Table III; Table II is experiment configuration. Cite §VI-A/Table III for the count, Table II for driver/device configuration.

## Versions and access

- https://arxiv.org/abs/2605.03812v2
- https://arxiv.org/html/2605.03812v2
