---
type: "source"
kind: "paper"
title: "RSSD: defend against ransomware with hardware-isolated network-storage codesign and post-attack analysis"
author: ["Reidys, Benjamin","Liu, Peng","Huang, Jian"]
issued: "2022-02-22"
publisher: "Proceedings of the 27th ACM International Conference on Architectural Support for Programming Languages and Operating Systems"
container-title: "Proceedings of the 27th ACM International Conference on Architectural Support for Programming Languages and Operating Systems"
page: "726-739"
doi: "10.1145/3503222.3507773"
isbn: "9781450392051"
link: "https://doi.org/10.1145/3503222.3507773"
edition: "ASPLOS 2022 proceedings-format author copy, 14 pages"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Service restoration and backup readiness after infrastructure failures"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://jianh.web.engr.illinois.edu/papers/rssd-asplos2022.pdf"
license: "Exact author edition restricts copying beyond personal/classroom use; permission required for wider reposting"
---

# RSSD: defend against ransomware with hardware-isolated network-storage codesign and post-attack analysis

**Provenance.** Imported from Escher’s dot draft (RSSD - Storage Restoration and Evidence Retention.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f2, f3 against the [primary source](https://jianh.web.engr.illinois.edu/papers/rssd-asplos2022.pdf); remaining draft material was retained under the two-fact import rule, without independent replication. Full text is unavailable for this edition: its first-page copying notice states "requires prior specific permission and/or a fee". No full-text reproduction made.

## Who is behind it

UIUC/Penn State developers; NSF/ARO-funded self-evaluation.

## Facts

- A "Cosmos+ OpenSSD FPGA development board" implements SSD-controlled retention and Ethernet offload outside the OS (§§5–6). As of 2026-10-15; original source account/analysis. ^f1
- Thirteen ransomware samples ran in a VM; RSSD reports "4.2× on average" recovery-time reduction in the FlashGuard comparison, conditional on remote data availability (§7.6). As of 2026-10-15; original source account/analysis. ^f2
- Storage-operation chain reconstruction took "2.6–52.5 seconds" on those samples, starting after packed data reached the remote server (§7.7), not detection or restoration time. As of 2026-10-15; original source account/analysis. ^f3
- With failed offload and exhausted local capacity, the design will "stop issuing I/O requests", sacrificing filesystem availability rather than retained data (§5.4). As of 2026-10-15; original source account/analysis. ^f4

## Views

Authors advocate zero-loss recovery (§8.2). Their prototype supports conditional storage restoration, not protection against firmware compromise or data theft. ^v1

## Summary

RSSD moves retention and operation logging into SSD firmware and offloads retained historical data to remote storage through an isolated network path. Its ransomware experiments report faster conditional restoration and rapid reconstruction of storage-operation evidence, while lack of offload capacity eventually stops filesystem operations and trusted firmware/remote storage remain necessary.

## Key numbers

Thirteen ransomware samples; 4.2× mean conditional recovery improvement (§7.6; f2); storage-chain analysis 2.6–52.5 s (§7.7; f3).

## Methods and limits

Trusted SSD firmware and owner-restricted remote access assumed; recovery may use another isolated computer (§3). Outage fail-closure is specified, not separately measured.
