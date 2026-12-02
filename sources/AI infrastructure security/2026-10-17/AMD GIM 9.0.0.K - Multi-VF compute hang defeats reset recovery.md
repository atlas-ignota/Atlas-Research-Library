---
type: source
kind: webpage
title: "GIM 9.0.0.K Release Note"
author: ["AMD"]
issued: 2026-05-15
publisher: "AMD MxGPU-Virtualization"
link: "https://github.com/amd/MxGPU-Virtualization/releases/tag/9.0.0.K"
tier: 2
bib: page
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: unreviewed
standing: noncanonical
---

# GIM 9.0.0.K Release Note

## Provenance
Read the AMD release's supported hardware and Known Issues. Release date verified in native HTML relative-time metadata, 2026-05-15T21:24:59Z. Found by following SR-IOV reset-recovery documentation.

## Who is behind it
AMD publishes its GIM SR-IOV driver release and limitations. Original vendor operational observation; no independent replication here.

## Facts
- Known Issues describes MI300X multi-VF CPX+NPS4 compute-engine hang followed by VF FLR producing "a failed Mode-1 reset", requiring "a full system power cycle to recover". As of this release; original vendor report. ^f1
- AMD says the issue "does not reproduce with DMA-only workloads" and is absent when resetting without active compute or using a single VF (Known Issues). Same release; original stated scope. ^f2

## Views
No quantified failure probability or malicious-attack assessment is provided. The release's narrow configuration qualification should be retained. ^v1

## Summary
A virtual-function reset is not an unconditional recovery guarantee. This version documents a concrete failure when active compute across multiple VMs hangs and recovery initiates FLR. The condition depends on the stated hardware, partition modes and workload class.

A full power cycle is destructive to live execution and is not a state-preserving containment path. The note does not say that an attacker deliberately induced the issue, that every subsequent version remains affected, or that all SR-IOV configurations behave this way.

## Key numbers
Release 9.0.0.K; no failure frequency, stop latency or state-survival measurement.

## Methods and limits
Vendor Known Issues entry, not an adversarial evaluation. Other hardware/VF combinations in the support table are not evidence of the same failure.
