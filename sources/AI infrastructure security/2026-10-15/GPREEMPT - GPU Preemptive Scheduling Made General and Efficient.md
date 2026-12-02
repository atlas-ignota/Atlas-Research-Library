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
title: "GPREEMPT: GPU Preemptive Scheduling Made General and Efficient"
author: ["Fan, Ruwen","Ren, Tingxu","Xie, Minhui","Gao, Shiwei","Shu, Jiwu","Lu, Youyou"]
issued: "2025-07"
publisher: "USENIX ATC25"
link: "https://www.usenix.org/conference/atc25/presentation/fan"
tier: 2
---

# GPREEMPT: GPU Preemptive Scheduling Made General and Efficient

**Provenance.** Read original ATC 2025 PDF §§2–5 following the nonterminating-kernel limitation in ordinary checkpointing. Publication details from USENIX page/byline, pp.263–272.

**Who is behind it.** Tsinghua researchers evaluate modified GPU drivers and their runtime. Local scheduling experiments, not a containment product validation.

## Facts

- Driver modification enables "timeslice reconfiguration" and supplies APIs integrated into user programs (§4, p.267). As of July 2025; original implementation. ^f1
- With no predictive hint, average measured additional latency is "200 µs"; with hints, single-latency-critical-task scenarios are "less than 40 µs" (§5.3/Fig.6). Same date; original local scheduling results. ^f2
- The more complex ten-task case adds "about 500 µs" (§5.3). Same date; original measured average, not a worst-case bound. ^f3

## Views

- Fan and colleagues argue hardware context switching can preempt non-idempotent kernels without reset/recomputation. Their evidence spans evaluated workloads; no malicious-context robustness claim is established. ^v1

## Summary

GPREEMPT is relevant because it avoids the kernel-completion boundary used by many checkpoint systems. It repurposes a GPU driver's timeslice allocation to make low-priority tasks yield, preserving their context rather than killing and replaying idempotent kernels. A hint during CPU preparation starts preemption before the latency-critical kernel arrives.

The headline below40 microseconds measures added service latency after this overlap in selected single-task scenarios. It does not measure a fleet-wide administrative freeze or even the full hardware context-switch duration. Without the hint, reported average latency is closer to 200 microseconds; with ten co-located tasks, approximately 500 microseconds.

This establishes a useful local mechanism worth testing for forced nondestructive suspension. It is not a complete containment result: time slicing normally returns to the suspended task, CPU execution and networking need separate control, and the work does not export a portable checkpoint or durable evidence. Its evaluation uses individual A100 40 GB and MI100 platforms, modified trusted drivers and cooperating API integration. A compromised host can fall outside that enforcement boundary.

## Key numbers

- §5.3/Fig.6:average200 µs without hints, <40 µs selected single-task cases with hints, about 500 µs ten-task case; ^f2–f3.
- §3.1: 44.3 MB A100 context footprint is an architectural estimate, not bytes exported as evidence.
- §5.1:single A100 40 GB platform and separate MI100 platform; no multi-node timing.

## Methods and limits

DISB inference plus synthetic graph/scientific workloads; averages and local service latency. No enduring all-work stop, compromised-driver resistance, confidential GPU or acquisition-completeness evaluation.
