---
type: "source"
kind: "paper"
title: "Trustworthy and Controllable Professional Knowledge Utilization in Large Language Models with TEE-GPU Execution"
author: ["Cai, Yifeng","An, Zhida","Meng, Yuhan","Liu, Houqian","Wang, Pengli","Lei, Hanwen","Guo, Yao","Li, Ding"]
issued: "2025-12-18"
publisher: "arXiv"
link: "http://arxiv.org/abs/2512.16238"
doi: "10.48550/arXiv.2512.16238"
arxiv: "2512.16238"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Trustworthy and Controllable Professional Knowledge Utilization in Large Language Models with TEE-GPU Execution

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Trustworthy and Controllable Professional Knowledge Utilization.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: arXiv v2, 2025-12-19; initial 2025-12-18 independently confirmed by the recovered bibliography. The initial prescribed bibliography lookup failed with HTTP 429/503; a serial retry later in this run succeeded.

**Who is behind it.** All eight bylines identify Peking University. Authors evaluate their own PKUS system; preprint. No funding statement inspected.

## Facts

- Per-provider adapters reside on CPU-side TEE while backbone runs on RTX 3090 GPUs. Exact excerpt: "per-data provider adapters reside in their corresponding enclaves on the TEE-capable CPU" (5.1 Testbed). As of 2025-12-19 v2. Original author testbed description; same paragraph identifies EPYC 7302 and two RTX 3090. ^f1
- All reported benchmark numbers average three runs. Exact excerpt: "All reported numbers are averaged over three runs" (5.1 Metric). As of 2025-12-19 v2. Original author evaluation methodology. ^f2

## Views

- Cai and colleagues propose revocable use of professional knowledge through their PKUS architecture. Their qualitative deletion discussion is distinct from a measured distribution of deletion times or proof that every copy is retired. ^v1

## Summary

The preprint divides execution between protected per-provider adapters on a TEE-capable CPU and a backbone running on GPUs. This placement is essential to interpreting the title: the tested system is not evidence of a GPU TEE. The sampled methods also state that reported numbers average several runs. The paper describes a revocation marker and discusses deletion in qualitative security terms, while its scaling study uses adapter replication. Those elements support reading it as a particular system design and self-evaluation, not as independently verified all-copy removal of knowledge or weights. This import did not run the artifact, inspect figures, test attestation or measure deletion. The inspected December 19, 2025 arXiv revision is recorded separately from the recovered December 18 initial-submission date. Its value is in defining one protected-knowledge architecture and making the execution and revocation boundary concrete.

## Key numbers

- Per-provider adapters reside on CPU-side TEE while backbone runs on RTX 3090 GPUs. (see [[#^f1]]).

## Methods and limits

Read title/byline/license, revocation-marker, testbed/metrics, scaling and qualitative security discussion; no artifact or figure inspection/replication.

## Source and versions

- https://arxiv.org/html/2512.16238v2
- https://arxiv.org/abs/2512.16238
