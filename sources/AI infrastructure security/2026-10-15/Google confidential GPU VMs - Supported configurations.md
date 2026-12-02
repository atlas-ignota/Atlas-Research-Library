---
type: "source"
kind: "webpage"
title: "Supported configurations"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/confidential-computing/confidential-vm/docs/supported-configurations"
accessed: "2026-10-15"
tier: 1
license: "https://creativecommons.org/licenses/by/4.0/"
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Supported configurations

**Provenance.** Official living documentation, read in English using ?hl=en; configuration and limitation sections and full machine table inspected. Footer updated October 15, 2026; that is not an original publication date.

**Who is behind it.** Google specifies its own offering, rather than independently testing confidentiality or incident-response capability.

## Facts
- The machine table marks live migration "Not supported" for both a3-highgpu-1g (Intel TDX plus NVIDIA) and g4-standard-48 (AMD SEV plus NVIDIA). As of 2026-10-15; original service specification. ^f1
- NVIDIA Confidential Computing instances "don't support the creation of clusters for multi-node workloads" (Limitations). Same date; original product restriction, not a universal limit of NVIDIA hardware. ^f2
- Intel TDX and AMD SEV-SNP instances "don't support kdump" and the page directs users to guest console logs (technology-specific limitations). Same date; original support boundary. ^f3
- Live migration is available for specified N2D/C3D configurations "running AMD SEV" (All Confidential VM instances; machine table). Same date; original specification. This exception has no GPU support in that table. ^f4

## Views
- Library inference: a CPU confidential-VM live-migration announcement cannot be reused as evidence that the provider can preserve a live confidential GPU workload during migration. ^v1

## Summary
Google exposes confidential GPU instances through ordinary Compute Engine resource configurations. The current table supports a single H100 configuration with Intel TDX and a G4 configuration with AMD SEV. These CPU protection technologies have different integrity and attestation properties; "confidential GPU" alone does not select a uniform CPU threat model.

The published configurations retain host control of lifecycle while excluding the migration facility that could otherwise transfer running state between hosts. Other primary Google documentation specifies stop/restart during maintenance for GPU VMs. None of this is a documented export of CPU RAM plus GPU registers, device memory and execution queues to an investigator.

The absence of kdump is another concrete constraint on ordinary crash-based evidence capture. Console logs can survive separately if emitted and retained, but they are not a substitute for a complete memory image. The multi-node restriction is a service limitation and should not be generalized to on-premises Blackwell multi-GPU confidential computing.

## Key numbers
- Two GPU machine configurations in the inspected table: a3-highgpu-1g and g4-standard-48; both exclude live migration (f1).
- No supported multi-node clusters for this NVIDIA Confidential Computing service (f2).

## Methods and limits
Documentation inspection only; no tenant deployment or privileged provider experiment. Product restrictions can change. Internal provider recovery tools may exist beyond public customer APIs; this source does not document them.
