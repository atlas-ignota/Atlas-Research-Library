---
type: "source"
kind: "paper"
title: "Hardware Mechanisms to Dynamically Throttle AI Performance"
author: ["Ma, Haiyue","Malek, Lauren","Forzani, Joseph","Wentzlaff, David"]
issued: "2026-07-20"
publisher: "arXiv"
doi: "10.48550/arXiv.2607.18069"
arxiv: "2607.18069"
link: "https://arxiv.org/abs/2607.18069"
edition: "arXiv v1, July 20, 2026; HTML edition"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://arxiv.org/abs/2607.18069v1"
---

# Hardware Mechanisms to Dynamically Throttle AI Performance

**Provenance.** Imported from Escher’s dot draft (Dynamic AI Throttling - Simulated Hardware Enforcement and Trigger Assumptions.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/abs/2607.18069v1); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Princeton researchers evaluating their design, funded by university AI and engineering initiatives.

## Facts

- AccelSim, a "cycle-level GPU architectural simulator", models A100-like hardware; ten candidate knobs narrow to four memory-system throttlers (§§3.1,4,10). As of 2026-10-15; original source account/analysis. ^f1
- Prefill performance falls "80%" at one-eighth L2 associativity; decode falls 80% at eightfold L2 latency, for selected GEMM kernels (Table 2, §3.2). As of 2026-10-15; original source account/analysis. ^f2
- Following simulated cuts, prefill reaches a new "steady state" in approximately 5K cycles for shared-memory ports, 5–7K for L2 response rate and 80K for associativity (§5, Figure 6). As of 2026-10-15; original source account/analysis. ^f3
- Three model-shaped estimates use "aggregating the runtimes" of five kernels; element-wise kernels and inter-kernel effects are excluded (§8.1.1). As of 2026-10-15; original source account/analysis. ^f4

## Views

Authors argue software cannot circumvent these caps (§8.4). That depends on the assumed control boundary; slowing kernels does not establish reduced harmful capability. ^v1

## Summary

The paper models GPU controls that reduce inference-kernel speed after a trigger. It supplies actuator tradeoffs and simulated response times; the trigger, trusted implementation and impact on dangerous behavior require separate evidence.

## Key numbers

80% performance cuts for the specified prefill/decode kernel settings (Table 2; f2).

## Methods and limits

Trusted trigger path, unalterable throttling hardware and software-hidden controls are assumed (§2.4). No fabricated throttler, adversarial enforcement trial or complete-model runtime measurement. Kernel selection uses real-A100 profiling (§8.1.3); enforcement results are simulated.
