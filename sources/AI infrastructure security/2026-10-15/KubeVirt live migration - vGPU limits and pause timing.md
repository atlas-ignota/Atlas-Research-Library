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
title: "Live Migration"
author: ["KubeVirt Project"]
publisher: "KubeVirt User Guide"
link: "https://kubevirt.io/user-guide/compute/live_migration/"
tier: 2
---

# Live Migration

**Provenance.** Read general convergence settings and Live migration with NVIDIA vGPUs in the current guide. vGPU feature labeled v1.9 Alpha; no issue date inferred.

**Who is behind it.** Upstream implementation documentation, subject to alpha-feature changes; no independent test.

## Facts

- Alpha supports a "single NVIDIA vGPU" exposed as a mediated device, excluding PCI passthrough, SR-IOV, multiple vGPUs and postcopy (§Live migration with NVIDIA vGPUs). As of 2026-10-15; original scope. ^f1
- Even idle vGPU dirtying usually misses the "~300 ms" QEMU target; with workload disruption, "disruption means pausing the guest until the migration finishes" (§Limits). Same date; original guidance, not measured fleet latency. ^f2
- Before switchover the default path may wait for "completionTimeoutPerGiB" multiplied by VM size (§Limits). Same date; original timing policy. ^f3

## Views

- KubeVirt recommends enabling workload disruption for most vGPU migrations when precopy fails to converge. This trades availability for eventual completion; no hostile-guest guarantee is stated. ^v1

## Summary

KubeVirt makes GPU migration a specialized path rather than a property inherited from ordinary virtual machines. Its alpha feature accepts one mediated NVIDIA device, requires compatible source/destination GPU support and lacks postcopy. When precopy does not converge, the practical fallback pauses the guest while completing transfer.

The delay before that pause is separate from pause duration. The guide describes a completion timeout scaled by VM size, followed by disruption. An alpha stall detector can switch sooner. Consequently a small target downtime or administrative migration acceptance cannot be treated as a rapid containment deadline.

General concurrency and bandwidth defaults further limit extrapolation to simultaneous cluster capture. The sample config specifies five parallel migrations per cluster, two outbound per node and 64 MiB/s per migration. These are settings, not measured performance. The guide is internally inconsistent about its default completion timeout: sample 800 versus narrative150 seconds/GiB, so neither is used here as a reliable emergency bound.

## Key numbers

- One vGPU per supported VM; approximately 300 ms default convergence target, ^f1–f2.
- General sample: five concurrent migrations/cluster, two outbound/node,64 MiB/s; configuration example.
- Default timeout inconsistency: 800 in sample versus 150 in narrative.

## Methods and limits

Specification/guidance only. No hostile guest/host, many-node halt timing, durable evidence or confidential-GPU benchmark.
