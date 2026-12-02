---
type: "source"
kind: "paper"
title: "Can Applications Recover from fsync Failures?"
author: ["Rebello, Anthony","Patel, Yuvraj","Alagappan, Ramnatthan","Arpaci-Dusseau, Andrea C.","Arpaci-Dusseau, Remzi H."]
issued: "2020-07"
publisher: "USENIX Association, 2020 USENIX Annual Technical Conference"
link: "https://www.usenix.org/conference/atc20/presentation/rebello"
original: "https://www.usenix.org/system/files/atc20-rebello.pdf"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Can Applications Recover from fsync Failures?

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Can Applications Recover from fsync Failures.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.usenix.org/system/files/atc20-rebello.pdf); this is a source reading, without experimental replication.

## Who is behind it

Publisher original, main §§1–8 read. Wisconsin researchers evaluate their own CuttleFS; NSF/DOE and VMware/NetApp/Intel supported the work (§8, p.764). No independent replication.

## Facts

- Filesystem fault experiments use Ubuntu with Linux 5.2.11 and evaluate ext4 ordered/full-data modes, XFS and Btrfs. Exact excerpt: "Linux kernel version 5.2.11" (section 3.2.2, Experiment Overview, printed p.755). As of 2020. Original experiment. ^f1
- All evaluated filesystems mark failed-fsync pages clean; ext4/XFS retain latest-write memory contents while Btrfs restores disk-consistent memory state. Exact excerpt: "mark the page clean even after fsync fails" (section 3.3.4, File System Summary, printed p.758). As of 2020. Original experiment. ^f2

## Views

- The authors recommend recovery from persistent on-disk state and low-level fault injection that exercises filesystem error-handling paths. ^v1

## Summary

The study injects targeted block failures into ext4, XFS and Btrfs and examines subsequent filesystem state. All tested filesystems mark relevant pages clean after fsync failure, but their cached contents and error reporting differ. The authors then use CuttleFS, a FUSE filesystem emulating those reactions, to test five data-management applications. They find data loss, corruption and misleading success or failure outcomes; a process restart can reuse cached contents that differ from disk. The key implication is that applications cannot safely infer durability from ordinary restart behavior or a single error response. Findings concern tested versions, bounded workloads and transient failures, not every storage fault.

## Methods and limits

Publisher cover/byline, introduction, sections 3.2.2, 3.3.4, 4.1, 5 and conclusion passages.

Selected filesystem methods, summary, CuttleFS description and conclusion checked. Application table symbols not visually verified. No independent replication or current-version prevalence established.

**Full-text handling.** Tier 2; USENIX cover states open access; no restrictive notice found in extracted PDF.

## Source and versions

- https://www.usenix.org/system/files/atc20-rebello.pdf
