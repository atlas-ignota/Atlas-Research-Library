---
type: source
kind: paper
title: "Understanding The Security of Discrete GPUs"
author: ["Zhu, Zhiting", "Kim, Sangman", "Rozhanski, Yuri", "Hu, Yige", "Witchel, Emmett", "Silberstein, Mark"]
issued: 2017-02-04
publisher: "Proceedings of the General Purpose GPUs"
link: "http://dx.doi.org/10.1145/3038228.3038233"
doi: "10.1145/3038228.3038233"
license: "http://www.acm.org/publications/policies/copyright_policy#Background"
tier: 1
bib: verified
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: unreviewed
standing: noncanonical
---

# Understanding The Security of Discrete GPUs

## Provenance
Read the [author PDF](https://www.cs.utexas.edu/~witchel/pubs/zhu17gpgpu-security.pdf), especially §§4–6 and limitations. DOI helper verified title/byline/date. Found by following GPU-assisted malware citations.

## Who is behind it
University of Texas at Austin and Technion systems/security researchers. Author-developed attacks; older NVIDIA hardware and driver stacks.

## Facts
- Attack initialization requires "privileged access" (§6.2, p.7); the second implant runs on an embedded Falcon controller, outside ordinary CUDA kernels. As of 2017; original proof of concept. ^f1
- Complete microcode attack uses "the open source nouveau driver" (§6.3, p.8). Injection into NVIDIA's own microcode was checked, but the whole attack was not implemented there. Same edition; explicit implementation boundary. ^f2
- Starting with Maxwell, NVIDIA requires controller code "to be signed" (§6.4, p.8). Authors leave Pascal vulnerability analysis open. Same edition; original stated applicability limit. ^f3
- The strict-IOMMU experiment retained a stale mapping for "more than 24 hours" (§4, p.6), until the idle-SSH experiment ended; a different network-load condition used periodic refresh. Same edition; original measurement, not reset survival. ^f4

## Views
The authors argue GPU controllers, driver mappings and IOMMU caches belong in security analysis; the CPU/GPU boundary alone does not establish isolation. No quantified confidence or modern-generation exploit claim. ^v1

## Summary
This work distinguishes modified host-driver behavior from device-controller microcode. Both start from privileged compromise. Later unprivileged activity can use the planted capability, so removing the original privileged installer is not equivalent to reversing the installation.

The controller proof of concept targets a Tesla C2075-era environment. The authors acknowledge subsequent firmware authentication that may prevent it. Their IOMMU experiment also shows why the precise flushing mode and intervening workload matter.

These demonstrations broaden where an investigator must look. They do not show a persistent CUDA kernel defeating instruction-level preemption, survival through a GPU reset, or a many-host nondestructive freeze.

## Key numbers
§4: over 24 hours is stale address-translation lifetime under one idle workload (f4), not malicious instruction-stream continuity.

## Methods and limits
Controlled attacks and reverse engineering; trusted recovery authority was not adversarially tested. Full text unavailable: first-page notice says republication "requires prior specific permission". No reset-erasure measurement.
