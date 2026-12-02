---
type: "source"
kind: "paper"
title: "20 years of covert channel modeling and analysis"
author: ["Millen, Jonathan"]
issued: "1999"
publisher: "Proceedings of the 1999 IEEE Symposium on Security and Privacy (Cat. No.99CB36344)"
link: "https://doi.org/10.1109/SECPRI.1999.766906"
doi: "10.1109/secpri.1999.766906"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert-channel capacity and assurance limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# 20 years of covert channel modeling and analysis

**Provenance.** DOI verified; full byline and year supplemented from paper and author's list. [Author PDF](https://jonmillen.com/pubs/20yrcc.pdf), two pages, read completely.

**Who is behind it.** SRI researcher and former MITRE evaluator-support researcher. Wry retrospective, not a standards interpretation or measurement report.

## Facts

- Millen describes the rate values as "just guidelines" (§6, PDF p.2). Original participant recollection, 1999; compare the actual [[TCSEC - Orange Book covert-channel requirements and guidance]]. ^f1

## Views

- Millen challenges terminal-rate reasoning and asks how long a "512-bit encryption key" remains secret at one bit/second (§6). This is an illustrative risk question, not a certified threshold or timed experiment. ^v1

## Summary

The retrospective connects modelling, search, measurement and mitigation. Its numerical criticism is that modern hardware channels can be faster than old terminal benchmarks, while very valuable information can be short. Formal specification analysis can identify false flows and requires implementation correspondence.

## Key numbers

100 bits/second historical benchmark; 512-bit key example (§6).

## Methods and limits

Historical commentary; the brief assertion of real attacks supplies no auditable incident details.
