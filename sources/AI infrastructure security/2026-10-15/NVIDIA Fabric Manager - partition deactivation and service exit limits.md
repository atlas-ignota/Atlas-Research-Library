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
title: "NVIDIA Fabric Manager"
author: ["NVIDIA"]
publisher: "NVIDIA Data Center GPU documentation"
link: "https://docs.nvidia.com/datacenter/tesla/fabric-manager-user-guide/index.html"
tier: 3
---

# NVIDIA Fabric Manager

**Provenance.** Read partition deactivation and H100 failure/service-exit behavior in the current manual, last updated2025-11-14.

**Who is behind it.** Vendor platform guide; no independent containment test.

## Facts

- "Do not deactivate partitions when VMs are executing on the GPUs in the partition." (§Deactivating the Partition). As of 2026-10-15; original constraint; shutdown of the guest precedes deactivation. ^f1
- On H100, "Running CUDA jobs continue to run" on FM exit (§ABORT_CUDA_JOBS_ON_FM_EXIT); with persistence mode, new jobs may launch too. Same date; original behavior. ^f2
- GPU reset clears "hardware and software states" (§GPU VM System Reset Capabilities and Limitations). Same date; repeats the [nvidia-smi reset description](https://docs.nvidia.com/deploy/nvidia-smi/index.html), not separately read here; distinct from preservation. ^f3

## Views

- Library inference: stopping the fabric manager is not a GPU stop; partition deactivation has lifecycle prerequisites and cannot simply substitute for preserved suspension. ^v1
