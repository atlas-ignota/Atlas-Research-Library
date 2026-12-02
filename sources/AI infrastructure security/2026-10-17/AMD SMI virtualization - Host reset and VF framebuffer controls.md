---
type: source
kind: webpage
title: "AMD SMI CLI Tool — Usage Guide"
author: ["AMD"]
publisher: "AMD SMI for Virtualization documentation"
link: "https://instinct.docs.amd.com/projects/amd-smi-virt/en/latest/how_to/amdsmi_cli_usage.html"
tier: 3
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

# AMD SMI CLI Tool — Usage Guide

## Provenance
Read Reset commands and VF management examples in AMD SMI for Virtualization 64.6.1. The associated documentation identifies this as SR-IOV Linux-host tooling; it differs from bare-metal/guest AMD SMI.

## Who is behind it
AMD vendor command reference and examples. Intended administrative behavior, not a security evaluation.

## Facts
- Selected-GPU reset says "the physical XGMI hive that contains it is reset together" (Reset examples). As read 2026-10-17; original host-command scope for this tooling. ^f1
- A separate operation is labelled "Clean VF framebuffer" (Reset examples). Same date; original VF-memory cleanup operation, not a promise to retain execution state. ^f2

## Views
No hostile-kernel assessment or quantified effectiveness is supplied. ^v1

## Control and evidence limits
Examples invoke host administration. Reset and framebuffer cleanup are destructive controls; the page does not specify a saved instruction/register image, adversarial stop test, or guaranteed recovery. See [[AMD GIM 9.0.0.K - Multi-VF compute hang defeats reset recovery]] for a version-specific observed failure.
