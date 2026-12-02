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
kind: "webpage"
title: "NVIDIA CUDA Profiling Tools Interface (CUPTI) — CUDA Toolkit"
author: ["NVIDIA"]
publisher: "NVIDIA Developer"
link: "https://developer.nvidia.com/cupti"
tier: 3
---

# NVIDIA CUDA Profiling Tools Interface (CUPTI) — CUDA Toolkit

**Provenance.** Read Updates in CUDA Toolkit13.4 on the current CUPTI release page; page also includes13.4 Update1. No publication date inferred.

**Who is behind it.** Vendor release documentation for its own profiling interface.

## Facts

- "live vGPU migration is blocked while CUPTI is active and resumes only after cuptiFinalize() is called or the process exits." (§Updates in CUDA Toolkit13.4). As of 2026-10-15; original vendor restriction. ^f1

## Views

- Library inference: runtime profiling activity can obstruct the supported live-migration path. This does not establish that the guest can veto an independent hypervisor pause, nor that an unprivileged workload can enable every required profiling capability. ^v1
