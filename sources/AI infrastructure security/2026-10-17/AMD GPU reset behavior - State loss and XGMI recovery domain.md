---
type: source
kind: webpage
title: "GPU reset behavior on XGMI systems"
author: ["AMD"]
publisher: "AMD SMI documentation"
link: "https://rocm.docs.amd.com/projects/amdsmi/en/latest/conceptual/gpu-reset-behavior.html"
license: "MIT"
tier: 1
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

# GPU reset behavior on XGMI systems

## Provenance
Read the complete AMD SMI 27.1.0 conceptual page and its [documentation licence](https://rocm.docs.amd.com/projects/amdsmi/en/latest/license.html), following SR-IOV recovery leads. Source text identity checked after fetch-source. AMD GPU reset behavior - State loss and XGMI recovery domain - Full text.

## Who is behind it
AMD's own management documentation. Relevant implementation authority; configuration-dependent intended behavior, without an independent adversarial evaluation.

## Facts
- KFD recovery can "evict queues and invalidate runtime state"; applications should treat this as "fatal for their ROCr/HIP contexts" (KFD behavior during reset). As read 2026-10-17; original specified state loss. ^f1
- Applications must recreate "queues, memory allocations, streams, and loaded kernels" (same section). Same date; original lifecycle requirement. ^f2
- Reset of an XGMI-hive member can affect peers through link teardown and recovery (Hive-level effects). Anchor: "Peer GPUs can be interrupted". Same date; original topology/workload-dependent recovery boundary. ^f3

## Views
AMD recommends validating guest-triggered reset effects on the actual platform before relying on passthrough isolation; runtime visibility variables are not a kernel security boundary (Recommended isolation patterns). No numerical confidence or malicious-resistance test. ^v1

## Summary
GPU access assignment and reset containment have different boundaries. Environment variables select devices exposed through a runtime; kernel access controls and complete reset-domain assignment provide stronger isolation. Containers still share the host kernel/KFD stack.

Reset is destructive to runtime contexts. Pre-reset checkpointing may help recovery but does not remove the need to reinitialize ROCr. The page gives no way to preserve an arbitrary resisting kernel's instruction state at the moment of reset.

## Key numbers
Documentation version 27.1.0; no stop latency, failure frequency or preserved-state fraction.

## Methods and limits
Vendor guidance, with explicit dependence on driver, firmware, reset method, IOMMU/PCIe topology and traffic. No intentionally resistant GPU-kernel or compromised-host enforcement test.
