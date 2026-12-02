---
type: source
kind: webpage
title: "NVIDIA Multi-Instance GPU User Guide"
author: ["NVIDIA"]
publisher: "NVIDIA"
link: "https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/"
tier: 2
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

# NVIDIA Multi-Instance GPU User Guide

## Provenance
Read [Introduction](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/introduction.html) and [Getting Started](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/getting-started-with-mig.html), including driver clients, instance creation and architecture-specific reset behavior. Found through hardware-partitioning searches.

## Who is behind it
NVIDIA's own configuration guide. Demonstrations establish normal configuration behavior, not adversarial isolation assurance.

## Facts
- Introduction assigns separate memory-system paths to GPU instances and describes "fault isolation". As read 2026-10-17; original intended hardware resource boundary. ^f1
- Ampere enabling can fail because the device is "In use by another client" (Getting Started, Driver Clients); Hopper and later enablement no longer requires the same reset. Same date; original documented example and architecture distinction. ^f2
- Created MIG devices are "not persistent across system reboots" (Getting Started, instance creation); configuration must be recreated after GPU/system reset. Same date; original lifecycle specification. ^f3
- Instance administration may be delegated through "mig/config" capabilities (Getting Started, Device Nodes). Same date; original authority configuration, beyond an assumption that every operation is root-only. ^f4

## Views
NVIDIA presents partitioning as providing predictable resource availability despite another instance thrashing its own resources (Introduction). No resistant-kernel stopping benchmark. ^v1

## Summary
MIG partitions execution and memory resources in advance. That can limit interference across assigned instances, but the reviewed sections do not provide a state-preserving hostile-task freeze primitive.

Configuration authority and reset scope remain consequential. An active device user can block ordinary configuration/reset operations; enabling MIG has different reset requirements on Ampere and Hopper. A reset also destroys instance configuration, requiring administrative reconstruction.

## Key numbers
Architecture-specific partition counts vary; no administrative freeze or capture latency supplied.

## Methods and limits
Vendor configuration examples, including BlackScholes. No malicious kernel, compromised management driver, or many-host test. Resource partitioning is not itself proof of enforcement against the host that configures it.
