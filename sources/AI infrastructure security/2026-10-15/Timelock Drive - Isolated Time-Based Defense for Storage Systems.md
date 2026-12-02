---
type: "source"
kind: "paper"
title: "Timelock Drive: Isolated Time-Based Defense for Storage Systems"
author: ["Rosenblum, Jonah","Dong, Juechu","Chen, Peter M.","Narayanasamy, Satish"]
issued: "2026-07"
publisher: "USENIX Association"
container-title: "20th USENIX Symposium on Operating Systems Design and Implementation (OSDI 26)"
page: "1683-1698"
isbn: "978-1-939133-55-7"
link: "https://www.usenix.org/system/files/osdi26-rosenblum.pdf"
edition: "Final OSDI 2026 proceedings paper, 16 pages plus publisher cover"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Service restoration and backup readiness after infrastructure failures"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Timelock Drive: Isolated Time-Based Defense for Storage Systems

**Provenance.** Imported from Escher’s dot draft (Timelock Drive - Untrusted Versioning and Recovery Boundaries.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f2, f3 against the [primary source](https://www.usenix.org/system/files/osdi26-rosenblum.pdf); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Michigan designers evaluate their own NSF-funded prototype (p.1695).

## Facts

- An isolated checker enforces physical-block timelocks; administrators, OS and versioning remain on the "untrusted host" (§§2,3.2,4.1). As of 2026-10-15; original source account/analysis. ^f1
- The Ethernet-separated Raspberry Pi 5 prototype recovered filesystem state "for every sample" among 18 ransomware samples (§§7.1–7.2). As of 2026-10-15; original source account/analysis. ^f2
- "all other experiments" colocated host/checker, including simulated-corruption recovery timing (§§7.1,7.4); these do not measure isolated end-to-end performance. As of 2026-10-15; original source account/analysis. ^f3
- Dafny proofs cover timelock transitions and metadata replay, but rely on a "trusted but unverified Rust function" for disk commands (§6). As of 2026-10-15; original source account/analysis. ^f4

## Views

Authors argue isolated timelocks improve backup trust (§9). Prototype recovery supports a narrower claim than comprehensive hostile-administrator resistance. ^v1

## Summary

Timelock Drive enforces temporary immutability of physical disk blocks in an isolated checker, allowing backup versioning software itself to remain untrusted. Eighteen isolated-controller ransomware tests restored filesystem state, but performance tests colocate the checker with the host and formal proofs retain trust in disk-command code, persistence modeling and the proof toolchain.

## Key numbers

Eighteen ransomware samples recovered in the separated-controller configuration; other experiments colocated checker and host (§§7.1–7.2; f2–f3).

## Methods and limits

Recovery requires sufficient retention, a nondecreasing clock, identified intrusion time, and resetting untrusted components; physical attacks/exfiltration are excluded (§§2,4.7). The proof assumes accurate disk-persistence modeling and correct theorem provers (§6.3).
