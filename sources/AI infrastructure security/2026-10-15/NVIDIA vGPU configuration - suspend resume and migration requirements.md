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
title: "Modifying a VM’s NVIDIA vGPU Configuration"
author: ["NVIDIA"]
publisher: "NVIDIA vGPU Software User Guide"
link: "https://docs.nvidia.com/vgpu/latest/grid-vgpu-user-guide/modifying-vgpu-configuration.html"
tier: 3
---

# Modifying a VM’s NVIDIA vGPU Configuration

**Provenance.** Read migration prerequisites and suspend/resume procedures in the current manual; last-updated marker2026-09-29, no original issue date inferred.

**Who is behind it.** Vendor compatibility documentation, with strong product knowledge but no independent latency study.

## Facts

- On supported KVM hosts, state is saved using "virsh save" and restored later (§Suspending and Resuming a VM Configured with vGPU). As of 2026-10-15; original procedure. ^f1
- "vGPU migration is disabled" with unified memory, CUDA debuggers or profilers enabled (§Migrating a VM Configured with vGPU). Same date; original compatibility restriction. These features require host configuration. ^f2
- Source/destination GPUs must be "of the same type", with compatible ECC and NVLink topology (same section). Same date; original requirements. ^f3

## Views

- NVIDIA presents supported hypervisor save/migration as preservation mechanisms; no measured completion guarantee is supplied. ^v1
