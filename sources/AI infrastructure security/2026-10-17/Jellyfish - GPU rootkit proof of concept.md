---
type: source
kind: webpage
title: "Jellyfish — GPU rootkit PoC by Team Jellyfish"
author: ["Team Jellyfish"]
publisher: "GitHub"
link: "https://github.com/LucaBongiorni/jellyfish"
tier: 3
bib: page
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: unreviewed
standing: noncanonical
---

# Jellyfish — GPU rootkit proof of concept

## Provenance
Read the preserved repository README and raw README. Original x0r1/jellyfish URL returned 404. The surviving LucaBongiorni copy is a preservation route, not evidence of that account's authorship. Found through later forensic research and contemporary coverage. Historical 2015 dating is corroborated by [[McAfee Labs Threats Report August 2015 - GPU malware]], not a dated README.

## Who is behind it
Attributed to Team Jellyfish; authors' identities, funding and independent validation are not established. The README advertises capabilities without reproducible results.

## Facts
- It describes a "userland gpu rootkit proof of concept" using "LD_PRELOAD" and "OpenCL" (README opening). Read 2026-10-17; original project description. CPU-side hooking remains part of the design. ^f1
- The README claims support for "Nvidia and AMD graphics cards" (opening). Same access date; unverified compatibility claim, not a test matrix. ^f2

## Views
The team claims GPU memory and DMA make analysis harder (Advantages). These are project claims; no measured concealment or resistance-to-stop result is provided. ^v1

## Control and evidence limits
No execution performed in this review. The README supplies no hostile-kernel preemption, GPU-reset, reboot-survival or state-preserving containment experiment. Its analysis-tool availability claim is historical and unsupported as a current statement.
