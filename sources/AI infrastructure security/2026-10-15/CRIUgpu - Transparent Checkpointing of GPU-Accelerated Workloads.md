---
type: source
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation","Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "CRIUgpu: Transparent Checkpointing of GPU-Accelerated Workloads"
author: ["Stoyanov, Radostin","Spišaková, Viktória","Ramos, Jesus","Gurfinkel, Steven","Vagin, Andrei","Reber, Adrian","Armour, Wesley","Bruno, Rodrigo"]
issued: "2025-02-23"
publisher: "arXiv"
link: "https://arxiv.org/abs/2502.16631"
arxiv: "2502.16631"
license: "CC BY-SA 4.0"
tier: 1
---

# CRIUgpu: Transparent Checkpointing of GPU-Accelerated Workloads

**Provenance.** Read v1 PDF §§3–5 and Tables1–4 via fetch-source after searching GPU/CRIU measurements. bib verified the record; arXiv links CC BY-SA4.0. Full text: CRIUgpu - Transparent Checkpointing of GPU-Accelerated Workloads - Full text.

**Who is behind it.** Oxford, Masaryk University, NVIDIA, Google, Red Hat and INESC-ID/IST researchers and engineers. Authors implement and benchmark their own system, released upstream in CRIU 4.0; vendor/platform affiliations favor adoption.

## Facts

- CUDA lock uses a timeout, "10 seconds by default" (§3.1.1, p.5); expiration triggers an attempt to restore tasks to their prior state. As of February 2025; original implementation description. ^f1
- Measured support is "single-node with multiple GPUs" (§4.5, p.8), with 1/2/4-device tests; this edition lacks NCCL checkpoint support. Same date; original scope disclosure. The ten-server collection is not one distributed checkpoint. ^f2
- Table2's "CRIUgpu Checkpoint (s)" includes Llama3.1-8B: 77.40 s on H100 and 146.43 s on A100; restore38.83/98.91 s. GPT2-XL: 88.81/130.81 s checkpoint and 43.43/145.14 s restore. Same date; original measurements, p.9. ^f3
- Table3 reports "Checkpoint size (GB)": GPT2-S on 1/2/4 A100s produces9.94/20.46/41.01 GB and takes 12.78/26.49/55.09 s to checkpoint; restore8.32/17.22/35.13 s. Same date; original measurements, p.10. ^f4
- When a container is already frozen, the CUDA workflow "resumes its execution" before acquiring compatible locks (§4.3, p.7). Same date; original implementation description. ^f5

## Views

- Stoyanov and colleagues argue driver-backed snapshots avoid steady-state interception overhead and give consistent CPU/GPU recovery. Evidence is successful benign workloads; no malicious-kernel/host guarantee is established. ^v1

## Summary

CRIUgpu combines CPU process capture with vendor-specific GPU plugins. NVIDIA's path first blocks CUDA APIs and waits for active operations, copies GPU state into driver-managed host memory and releases GPU resources. CRIU then captures CPU state. Restoring rebuilds allocations, mappings, streams and contexts before unlocking execution. AMD's plugin separately captures buffer objects, queue descriptors, events and topology through KFD ioctls.

The containment-relevant ordering constraint is substantial: freezing CPU threads first can deadlock CUDA locking. The paper therefore avoids the cgroup freezer for this path, using ptrace and device hooks, and may temporarily resume an already-frozen container. CPU code can also react to a standalone GPU stall by restarting tasks, motivating coordinated CPU/GPU handling.

Experiments establish recoverable snapshots on individual machines and near-linear growth in checkpoint time with replicated GPU memory. They do not measure a coordinated many-node stop or evidence export under compromise. Waiting for outstanding CUDA work preserves a later quiescent state, rather than raw instruction state at the instant containment is requested. The NCCL limitation is historical; [[How NVIDIA NVLink 6 Delivers Multi-Layer Resiliency for AI Factories]] documents September 2026 prototype support.

## Key numbers

- Table2, p.9: Llama3.1-8B uses about 54 GB GPU memory; checkpoint/restore figures in ^f3.
- Table3, p.10: four-A100 CPU-freezing metric21.49 s; CPU-frozen metric33.58 s; total checkpoint55.09 s. These phases are not independent command-to-halt guarantees.
- §5.1: ten repetitions per experiment, reporting means/standard deviations; NVIDIA driver 565.57.01/CUDA 12.7.

## Methods and limits

Single-machine1–4 GPU experiments on heterogeneous servers, including HDD storage. CPU/memory/storage differences confound cross-GPU comparisons. No malicious persistent kernel, compromised driver, detector-evasion, fleet tail-latency or forensic-completeness benchmark. Timeout failure can leave work running; recovery is not immutable acquisition.

## Dot Escher import — 2026-10-15 — codex-1 — gpt-6 — CRIUgpu - Freeze Ordering and Single-Node Snapshot Limits

### Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

Original v1 HTML and author PDF inspected; bibliographic helper not run.

### Who is behind it

University, NVIDIA, Google and Red Hat authors evaluate their own implementation; partly EPSRC-funded.

### Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.
Original implementation and experiments, February 2025:

- Locking a CPU-frozen CUDA application can "block until the process is resumed" (§4.2); freeze ordering matters. ^c1-imp-20-f1

- Locking waits for active operations; "10 seconds by default" is its timeout, after which it attempts restoration, not assured capture (§3.1.1). ^c1-imp-20-f2

- Llama 3.1 8B on one H100: "CPU Freezing (s)" 26.85, total checkpoint 77.40, restore 38.83 (Table 2). Experiments repeat ten times (§5.1). ^c1-imp-20-f3

- "single-node" multi-GPU support excludes NCCL checkpointing in this edition (§4.5). ^c1-imp-20-f4

### Views

Stoyanov et al. argue locking enables consistent CPU-GPU restoration (§6). ^c1-imp-20-v1

### Summary and methods limits

Local capture is not a distributed cut. Multi-GPU tests reach four GPUs; hardware-family timings are confounded by different host resources (Tables 1–3). This does not measure forensic completeness, hostile-host enforcement, or worst-case stop-to-preservation latency.

### Bibliography verification

Matching 2502.16631v1 resolved with bib: verified; title and work identity checked. Read edition: https://arxiv.org/html/2502.16631v1.
