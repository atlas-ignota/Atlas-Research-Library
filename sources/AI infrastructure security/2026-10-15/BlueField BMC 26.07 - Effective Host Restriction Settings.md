---
type: source
kind: webpage
title: "NIC Subsystem Management — NVIDIA BlueField BMC Software 26.07"
author: ["NVIDIA"]
issued: 2026-09-01
publisher: "NVIDIA"
link: "https://networking-docs.nvidia.com/bluefieldbmc/26.07/nic-subsystem-management"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NIC Subsystem Management — NVIDIA BlueField BMC Software 26.07

## Provenance
Read privilege presets, configuration table, pending settings, parameter precedence and transition rules in the versioned BMC manual. Page updated September 1, 2026; issued records that revision. Complements [[Modes of Operation — NVIDIA BlueField BSP]], a different manual.

## Who is behind it
NVIDIA defines supported control of its own DPU/NIC subsystem. Strong authority for intended settings, without an independent escape test.

## Facts
- Default Privileged mode "Grants full access" to host firmware, flash and global configuration (PrivilegeMode table). Original vendor definition, September 2026 revision. ^f1
- Restricted preset disables firmware/flash access, NIC reset, port access and other host paths (Configuration Breakdown by Mode). A change requires a "System Power Cycle" (Logic and Constraints). Same revision; original supported behavior. ^f2
- Conflicting granular settings "take precedence" over global/functional flags (Parameter Precedence); effective and pending settings must be distinguished. Same revision; original semantics. ^f3

## Views
Library inference: verify effective granular restrictions after the required cycle. A Restricted label or pending configuration is insufficient evidence that the host has lost the relevant management powers. DPU/BMC administrator and firmware remain trusted. ^v1

## Summary
BlueField has a concrete host-restriction mechanism, but the default is permissive and configuration is more detailed than one mode name. The BMC can configure host privileges. A defender needs separate control of that administration path as well as a tested data-plane policy.

## Key numbers
- Software manual26.07, September 1 revision; no resistance rate or containment latency published in the inspected section.

## Methods and limits
Version-specific vendor management semantics, not proof of non-bypassability. No conclusion about survival after DPU/BMC compromise.
