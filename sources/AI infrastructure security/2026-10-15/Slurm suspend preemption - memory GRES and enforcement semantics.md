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
title: "slurm.conf — Slurm configuration file"
author: ["SchedMD"]
publisher: "Slurm documentation"
link: "https://slurm.schedmd.com/slurm.conf.html"
tier: 2
---

# slurm.conf — Slurm configuration file

**Provenance.** Read PreemptMode/PreemptParameters in current slurm.conf manual. Checked [cgroups documentation](https://slurm.schedmd.com/cgroups.html) and [official proctrack/cgroup implementation](https://raw.githubusercontent.com/SchedMD/slurm/master/src/plugins/proctrack/cgroup/proctrack_cgroup.c) to qualify the signal description.

**Who is behind it.** Maintainer documentation and source code; accurate for specified configuration, not a benchmark of an arbitrary installed cluster.

## Facts

- Suspend retains memory and "Suspended jobs will not release GRES." (PreemptMode=SUSPEND). As of 2026-10-15; original specification. GPU resources are therefore not reclaimed for a preemptor. ^f1
- Manual sequence uses "SIGTSTP", then a default 2 s grace, then "SIGSTOP"; resume sends "SIGCONT" (PreemptParameters=suspend_grace_time). Same date; original configuration semantics, not an empirical delay bound. ^f2
- SUSPEND preemption requires "GANG" scheduling (PreemptMode). Same date; original requirement; later automatic resumption is part of this scheduling mode. ^f3
- Official proctrack/cgroup code instead dispatches its stop path to "cgroup_g_step_suspend" (proctrack_cgroup.c, current master, stop handling). Same date; original implementation. The manual signal sequence is not every plugin's literal mechanism. ^f4

## Views

- Library inference: preserving allocated memory is useful for CPU state, but scheduler acknowledgement or CPU freezing alone does not certify that submitted GPU kernels, DMA or network operations stopped. ^v1

## Summary

Slurm's SUSPEND mode is a memory-retaining scheduling operation, distinct from cancellation or requeue. It retains generic resources, including GPUs, which makes it unsuitable for a preemption policy whose purpose is to reclaim those devices. Gang scheduling can automatically resume suspended jobs, so a containment exercise would need to control the resume path too.

The manual describes an initial stoppable-work notification, a configured grace period and a final stop. The current cgroup process-tracking plugin uses the freezer for the final phase. Deployment configuration therefore matters: a source note should not equate every Slurm suspension with literal SIGSTOP delivery.

Neither mechanism is the CUDA-aware ordering protocol in [[CRIUgpu - Transparent Checkpointing of GPU-Accelerated Workloads]]. In that protocol, prematurely freezing CPU threads can block subsequent GPU locking. Keeping CPU RAM and device allocations resident also differs from making a durable snapshot. No inspected Slurm material measures coordinated command-to-last-GPU-quiescence across nodes, resistant kernels or compromised hosts.

An ordinary userspace process cannot simply ignore SIGSTOP under a trusted kernel; see the kernel freezer documentation. A host administrator with authority to thaw groups, move tasks, alter the driver or replace the agent is a different threat. This is an enforcement-boundary inference, not a measured Slurm escape.

## Key numbers

- Default suspend grace2 s, ^f2; a configuration interval, not a many-node suspend benchmark.

## Methods and limits

Live documentation/current-master code, not a pinned installation or executed test. No GPU state export, fleet latency, hostile-host or stealth evaluation.
