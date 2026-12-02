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
title: "VFIO device migration"
author: ["QEMU Project"]
publisher: "QEMU developer documentation"
link: "https://www.qemu.org/docs/master/devel/migration/vfio.html"
tier: 3
---

# VFIO device migration

**Provenance.** Read VFIO device states, P2P ordering and VM-state callbacks in current QEMU developer documentation.

**Who is behind it.** Upstream hypervisor implementation documentation, not a GPU containment benchmark.

## Facts

- P2P quiescence ensures "all outstanding P2P transactions are guaranteed to have been completed" before the device enters that state (§VFIO migration). As of 2026-10-15; original interface semantics. ^f1
- Multi-device migration requires all devices to "support P2P migration"; device transitions are not atomic across devices (same section). Same date; original requirement. ^f2
- Migration failure/cancellation returns the device to "_RUNNING" (VM/migration-state handlers). Same date; original behavior. ^f3

## Views

- Library inference: stopping vCPUs is insufficient evidence of GPU-engine quiescence unless the actual device/driver implements and completes the relevant stop transitions. ^v1
