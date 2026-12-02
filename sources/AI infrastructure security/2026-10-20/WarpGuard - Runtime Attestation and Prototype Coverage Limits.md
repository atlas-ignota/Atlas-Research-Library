---
type: "source"
kind: "paper"
title: "WarpGuard: Towards Control-Flow Attestation for Heterogeneous CPU-GPU Execution"
author: ["Lindenmeier, Christian","Orenbach, Meni","Awad, Amro","Schwarz, Fabian","Alder, Fritz","Atamli, Ahmad"]
issued: "2026-07-15"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.13640"
arxiv: "2607.13640"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Remote attestation of AI inference"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# WarpGuard: Towards Control-Flow Attestation for Heterogeneous CPU-GPU Execution

**Provenance.** Imported from the October 20 Escher dot draft; checked arXiv v1 threat model, implementation, performance and security evaluation, and discussion. Bibliography helper verifies the same title. The record and pinned v1 HTML describe one work.

**Edition read.** [Pinned arXiv 2607.13640v1](https://arxiv.org/html/2607.13640v1).

**Who is behind it.** NVIDIA and Oxford systems researchers evaluate their own CPU/GPU attestation prototype. EU Horizon Europe CASTOR funding is disclosed. The implementation and authors' security assessment have not been independently validated by this import.

## Facts

- The prototype does not verify all collected evidence: "CPU traces are collected and sent, but not verified" (§6.3). Launch-trace summaries require manual inspection against expected policies. As of v1, 2026-07-15; original implementation scope. ^f1

- Eight TensorRT inference workloads show basic-block tracing overhead from "15.5×" to "120×", versus function-level tracing at 1.9–6.9 times baseline (§7.1, inference-workload prose). These are different tracing granularities. Security evaluation practically tests GPU control-flow detection but says "We reason about" the CPU-to-GPU attack classes (§7.2). As of v1, 2026-07-15; original prototype measurements and evaluation scope, not demonstrated cross-boundary enforcement. ^f2

- OS, drivers, runtime, prover and verifier are trusted. The authors state "data-only attacks inside the GPU are out of scope" (§4); trace-buffer integrity and JIT-generated code remain limitations/future work (§8). As of v1, 2026-07-15; original threat model and limitations. ^f3

## Views

- Lindenmeier and colleagues propose joined CPU/GPU control-flow evidence for heterogeneous workloads because load-time identity alone does not trace subsequent execution. They discuss wider applicability, but the checked prototype and evaluation are on Jetson Orin Nano (§§6–8). ^v1

## Summary

WarpGuard collects execution evidence across a host and GPU, using software instrumentation on a Jetson platform. Its conceptual design reaches beyond the experimentally implemented checks: CPU traces are sent but not verified, and launch-policy violations require manual inspection. The security experiment demonstrates a GPU control-flow deviation, while CPU-to-GPU classes are analyzed by reasoning. Runtime costs depend strongly on granularity and workload. For eight TensorRT inference workloads, basic-block tracing costs 15.5–120 times baseline, while coarser function-level tracing costs 1.9–6.9 times (§7.1); these do not represent the same evidence at different prices. The trusted base and exposed trace buffers also limit assurance. The work is therefore a useful prototype of runtime evidence collection, with explicit implementation gaps; it does not establish production control-flow enforcement, safe model behavior or rogue-agent containment. The paper itself identifies an additional integrity problem: a compromised kernel could alter software trace buffers before the host reads them. This is a limitation acknowledged by the authors, not an attack newly tested in this import. Its discussion of load-time measurement, runtime traces and policy checking supplies useful component distinctions, while the implemented verification boundary remains narrower than the joined design.

## Key numbers

- Eight inference workloads; 15.5–120 times basic-block overhead versus 1.9–6.9 times function-level overhead (§7.1, prose).

## Methods and limits

No code/artifact audit or independent experiments. Data-only GPU attacks are excluded; trace-buffer integrity and dynamically generated code need further work. No operational attack procedure is reproduced.
