---
type: source
kind: webpage
title: "The cuda-checkpoint Utility"
author: ["NVIDIA"]
publisher: "NVIDIA GitHub repository"
link: "https://github.com/NVIDIA/cuda-checkpoint/blob/main/README.md"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes","GPU runtime freezing and state preservation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The cuda-checkpoint Utility

**Provenance.** GPU reading subagent read current README's utility sequence and versioned support matrix on October 12, 2026; no publication date stated.

**Who is behind it.** NVIDIA's recovery-tool documentation, not a forensic validation study.

## Facts

- Suspend advances pending execution: "already-submitted CUDA work, including stream callbacks, are completed" (The Utility). October 2026; original specification. ^f1
- It then copies device memory to host and "all of CUDA’s GPU resources are released" (same section). Same date; original specification. ^f2
- The utility "does not suspend CPU threads" (same section). Same date; original specification. ^f3

- The support matrix starts process-tree integration at driver "570"/CRIU ≥4.0; 580 adds migration, 595 ARM and 610 specified IPC support. October 2026; original support specification, not fidelity measurement. ^f4

## Views

- NVIDIA describes CPU/GPU checkpoint integration for restoration; no forensic completeness/confidence claim. Errors need not leave a healthy process. ^v1

## Summary

Suspension blocks CUDA APIs, drains work, saves device allocations and tears down GPU resources. It changes the execution boundary and host memory. Library inference: a restorable image need not represent the state at the instant containment was requested.

## Key numbers

- Versioned feature support: see ^f4 (support matrix).

## Methods and limits

UVM and specified exported-handle IPC remain unsupported; current processes require sequential handling. No atomic cluster capture measurement.

## Freeze latency and resistance — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Re-read current README via fetch-source. Also read the [CUDA Driver API checkpoint specification](https://docs.nvidia.com/cuda/cuda-driver-api/cuda_driver_api/group__CUDA__CHECKPOINT.html), official [Python processCheckpoint sample](https://github.com/NVIDIA/cuda-samples/blob/master/python/2_CoreConcepts/processCheckpoint/README.md) and [issue30](https://github.com/NVIDIA/cuda-checkpoint/issues/30). These are supplemental primary specifications/reports, not a fresh experiment.

### Facts

- Driver610 IPC support still requires cuda-checkpoint to be "invoked on the processes in a job sequentially" (README,610 Features). As of 2026-10-15; original specification. Job-file launch/setup requirements also limit applying this path to arbitrary already-running jobs. ^f5
- The utility "does not attempt to keep the process in a good state" after certain checkpoint/restore errors (README, Functionality). Same date; original limitation. Successful preservation cannot be presumed after failure. ^f6
- A lock timeout leaves the process "in the RUNNING state" (Driver API, cuCheckpointProcessLock). Same date; original API semantics. The timeout bounds an attempt, not a guaranteed completed stop. ^f7
- Official sample lists "Confidential Computing mode and vGPU guests" as unsupported when the first lock returns CUDA_ERROR_NOT_SUPPORTED (sample, Unsupported configurations). Same date; original sample scope; do not confuse this process API with supported hypervisor vGPU save/restore. ^f8
- User tkj666 reported that checkpointing a second OpenMPI-launched NCCL process "will hang" until the first unlocks (issue30,2025-06-16;driver 575.57.08). Maintainer rst0git confirmed then-current NCCL non-support on 2025-06-18. Historical original user report/maintainer acknowledgment, not an independent reproduction or a claim about every2026 configuration. ^f9

### Measurements and limits

The official sample's expected RTX4090/16 MiB self-checkpoint output reports lock0.578 ms, checkpoint268.369 ms, restore235.024 ms, unlock1.648 ms, total 505.618 ms. This small precompleted-buffer example is not inference, distributed training or a resistant-kernel benchmark. The sample itself says timings vary.

For substantial measured training snapshots, see [[CRIUgpu - Transparent Checkpointing of GPU-Accelerated Workloads]]. For later distributed support status, see [[How NVIDIA NVLink 6 Delivers Multi-Layer Resiliency for AI Factories]].

### Views

Library inference: a malicious or stuck nonterminating CUDA operation can obstruct a drain-dependent checkpoint, but no retrieved study measured an adversarial delay distribution. CPU code continues until separately suspended and can react to stalled device progress. A compromised kernel/driver sits inside this mechanism's trust boundary; successful self-reported state is insufficient proof of outside enforcement. ^v2
