---
type: "source"
kind: "webpage"
title: "Hibernation for Azure virtual machines"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/virtual-machines/hibernate-resume"
accessed: "2026-10-15"
tier: 3
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Hibernation for Azure virtual machines

**Provenance.** Official overview, supported-size list, limitations and stop-versus-hibernate FAQ read. Update date is not publication date.

**Who is behind it.** Microsoft documents a cost-management feature; no hostile-workload preservation experiment.

## Facts
- Hibernation signals the guest OS to perform "suspend-to-disk (S4)", stores memory on the OS disk, then deallocates the VM (How hibernation works). As of 2026-10-15; original behavior. ^f1
- Supported GPU sizes, up to 112 GB RAM, are "NVv4-series" and "NVadsA10v5-series" (Supported VM sizes). Same date; original list; NCCadsH100v5 is absent. ^f2
- Stop/deallocate shuts down "without persisting the memory contents" (FAQ). Same date; original distinction. ^f3

## Views
- Library inference: ordinary Azure hibernation supplies no documented preservation route for the confidential H100 SKU. Guest cooperation, supported OS and advance feature enablement are prerequisites. ^v1
