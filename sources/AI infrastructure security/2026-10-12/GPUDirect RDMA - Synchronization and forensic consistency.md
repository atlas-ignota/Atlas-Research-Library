---
type: source
kind: webpage
title: "GPUDirect RDMA"
author: ["NVIDIA"]
publisher: "NVIDIA"
link: "https://docs.nvidia.com/cuda/gpudirect-rdma/index.html"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GPUDirect RDMA

**Provenance.** GPU reading subagent read release 13.4 §§3.6–3.7 and 4.7 on October 12, 2026.

**Who is behind it.** NVIDIA architecture documentation; intended memory-ordering behavior, not forensic validation.

## Facts

- "Only CUDA synchronization and work submission APIs provide memory ordering of GPUDirect RDMA operations." (§3.7). October 2026; original specification. Concurrent kernels can observe stale, partial or reordered writes. ^f1
- A PID "does not identify a GPU VA space"; addresses can be reused across contexts/devices (§3.6). Same date; original specification. ^f2

## Views

- NVIDIA advises appropriate synchronization; registration affects synchronization behavior and may reduce performance (§3.7). Confidence unstated. ^v1

## Summary

NIC DMA can reach VRAM without staging through host memory. Library inference: pausing host threads does not by itself establish stable device evidence. A consistency claim must cover external writers, pending GPU work and address-space mappings.

## Key numbers

- Release 13.4; no forensic capture-time or consistency benchmark.

## Methods and limits

Architecture contract; no collection experiment. Synchronization orders work and can advance the state an investigator wanted to observe.
