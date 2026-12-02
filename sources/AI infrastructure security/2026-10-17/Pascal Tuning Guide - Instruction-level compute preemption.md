---
type: source
kind: webpage
title: "Pascal Tuning Guide"
author: ["NVIDIA"]
publisher: "NVIDIA"
link: "https://docs.nvidia.com/cuda/pascal-tuning-guide/index.html"
tier: 2
bib: page
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: unreviewed
standing: noncanonical
---

# Pascal Tuning Guide

## Provenance
Read current guide §1.4.7 and reproduction notice, following searches for hardware preemption. Page updated 2026-10-12; this is documentation of Pascal GP100, not a claim that the feature first appeared in 2026.

## Who is behind it
GPU vendor documents its own architecture. Authoritative for intended behavior; no independent security evaluation.

## Facts
- GP100 compute tasks can be "interrupted at instruction-level granularity" (§1.4.7). As read 2026-10-17; original vendor description. ^f1
- Execution context, including registers and shared memory, is "swapped to GPU DRAM" (§1.4.7). Same date; original description of local context preservation. ^f2

## Views
NVIDIA presents this as enabling long kernels without graphics timeout and interactive debugging (§1.4.7), without a malicious-resistance measurement. ^v1

## Summary
Instruction-level context switching is materially different from waiting for a thread block or kernel to finish. It places stopped execution context in device DRAM so another application can run.

The section describes a hardware capability for GP100. It does not specify an incident-response API that indefinitely prevents resumption, exports complete state, or remains trusted after driver/root compromise. Local saved context should not be equated with an independently retrievable checkpoint.

## Key numbers
Instruction-level granularity; no bound on interruption latency or exported-state completeness.

## Methods and limits
Vendor specification, no deliberately resistant-kernel test. Full text unavailable: Notice permits reproduction "only if approved in advance by NVIDIA in writing".
