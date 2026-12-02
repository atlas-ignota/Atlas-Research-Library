---
type: "source"
kind: "paper"
title: "The HitchHiker's Guide to High-Assurance System Observability Protection with Efficient Permission Switches"
author: ["Zhang, Chuqi","Zeng, Jun","Zhang, Yiming","Ahmad, Adil","Zhang, Fengwei","Jin, Hai","Liang, Zhenkai"]
issued: "2024-12-02"
publisher: "Proceedings of the 2024 on ACM SIGSAC Conference on Computer and Communications Security"
container-title: "Proceedings of the 2024 ACM SIGSAC Conference on Computer and Communications Security"
doi: "10.1145/3658644.3690188"
arxiv: "2409.04484"
link: "https://doi.org/10.1145/3658644.3690188"
edition: "CCS ’24 proceedings-format author copy, 15 pages; supplemental arXiv v1 appendices"
license: "CC BY-NC-SA 4.0"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://cse.sustech.edu.cn/faculty/~zhangfw/paper/hitchhiker-ccs24.pdf"
---

# The HitchHiker's Guide to High-Assurance System Observability Protection with Efficient Permission Switches

**Provenance.** Imported from Escher’s dot draft (HitchHiker - Preserving Logs Across OS Compromise.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://cse.sustech.edu.cn/faculty/~zhangfw/paper/hitchhiker-ccs24.pdf); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

System developers, publicly funded in Singapore, China and the US.

## Facts

- Across 100 repetitions and 100 µs–1 ms timer periods, stress-test worst-case "additional delay" was 12.12–14.96 µs beyond the period to in-memory protection, not persistence (§7.2, p.3907). As of 2026-10-15; original source account/analysis. ^f1
- The fastest of ten evaluated cases, repeated "50 times", lost at most 7/1,407 logs at 100 µs, versus 35/1,407 at 1 ms (§7.3, Table 5). As of 2026-10-15; original source account/analysis. ^f2
- At a 1 ms period, physical S2PT’s "geometric mean overheads" were 2.2%/9.7% versus no logging across five client/five server applications (§8.2). As of 2026-10-15; original source account/analysis. ^f3

## Views

Authors claim shorter protection windows (§11). Measurements support preservation of earlier evidence, not truthful post-compromise logging or a fully hardened implementation. ^v1

## Summary

HitchHiker isolates log handling and rapidly protects batches in memory using hardware permission changes, preserving evidence generated before an OS attacker can alter it. Timer experiments and a selected exploit show much shorter preservation windows with limited residual loss, while persistence, complete post-compromise truthfulness and unfinished timer hardening remain separate guarantees.

## Key numbers

100 timing repetitions; 12.12–14.96 µs extra in-memory delay (§7.2; f1). At most 7/1,407 versus 35/1,407 logs lost in the specified trials (§7.3; f2).

## Methods and limits

ARM-Juno R2 prototype; GPT functionality used FVP, performance was emulated. Initially honest logging and trusted firmware/hardware assumed. Timer protection and hypervisor-facing SMMU-interface protection remain incomplete; a compromised OS can stall retrieval (§§2.2,5.3,6,9).
