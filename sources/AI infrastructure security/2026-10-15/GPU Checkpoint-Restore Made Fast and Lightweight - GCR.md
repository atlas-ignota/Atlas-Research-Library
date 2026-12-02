---
type: source
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "GPU Checkpoint/Restore Made Fast and Lightweight"
author: ["Zeng, Shaoxun","Ren, Tingxu","Shu, Jiwu","Lu, Youyou"]
issued: "2026-02"
publisher: "USENIX FAST26"
link: "https://www.usenix.org/conference/fast26/presentation/zeng"
tier: 2
---

# GPU Checkpoint/Restore Made Fast and Lightweight

**Provenance.** Read FAST 2026 PDF §§3–6 following CRIUgpu/PhoenixOS comparisons. USENIX page verifies authors, February 2026, pp.239–254; no DOI stated. GPU-CR repository describes a later implementation building on GCR, not an independently validated edition.

**Who is behind it.** Tsinghua systems/storage researchers evaluate their design. Runnable PhoenixOS comparison is restricted to commit 47d64ab; supported frameworks differ.

## Facts

- Implementation "synchronizes all executing kernels before checkpointing" with cudaDeviceSynchronize (§5, p.246). As of February 2026; original design. ^f1
- Hardware is "2 A100-40GB GPUs with NVLink" (§6, p.246). Same date; original setup, not a multi-host benchmark. ^f2
- Checkpoint latency falls by "72.1% and 63.6%" versus cuda-ckpt/PhoenixOS (§6.1.3/Fig.11, pp.248–249), averaged across selected workloads. Same date; original comparison. ^f3
- Checkpoints currently reside in "CPU memory" (§5, p.246); other backends remain future work. Same date; original implementation limit. ^f4

## Views

- Zeng and colleagues argue separating buffer copying from driver-managed control-state capture combines fast copying with low steady-state overhead. This is a performance claim, not hostile-host enforcement. ^v1

## Summary

GCR intercepts memory allocation and copies data buffers itself, leaving control-state capture to the driver. It preserves buffer addresses by separating virtual and physical allocation. Use cases include training fault tolerance, inference cold starts and switching between training and serving.

Incremental capture avoids repeatedly copying read-only weights, tracks written KV-cache regions and uses CPU shadow execution with dirty templates. Some optimizations exploit framework behavior and wrap parameter/cache allocation. Missing metadata disables incremental support rather than establishing arbitrary-workload equivalence.

The synchronization boundary matters for containment. The paper assumes ordinary kernels finish quickly; it does not bound a nonterminating kernel's completion or test deliberate avoidance. Host-memory storage also differs from durable export: a compromised host can modify or lose it. Two-GPU tests are local, not distributed. Concurrent C/R and middle-of-kernel preemption remain future work.

## Key numbers

- §6.1.3/Fig.12: average data-copy bandwidth20.5 GB/s GCR,3.0 cuda-ckpt,11.2 PhoenixOS.
- §6.2/Fig.15: subsequent checkpoints reduce size86.6% and latency43.8% versus initial capture.
- §6.1.1: 54.2%/87.1% reductions are cold-start results including restore/application behavior, not emergency freeze times.

## Methods and limits

CUDA 12.6, two A100 40 GB GPUs; PyTorch, Transformers, vLLM, DeepSpeed. Older PhoenixOS baseline and unsupported cases disclosed. No fleet stop, malicious kernel, confidential GPU or immutable export evaluation.
