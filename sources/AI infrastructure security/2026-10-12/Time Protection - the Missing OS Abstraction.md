---
type: source
kind: paper
title: "Time Protection: the Missing OS Abstraction"
author: ["Ge, Qian", "Yarom, Yuval", "Chothia, Tom", "Heiser, Gernot"]
issued: 2018-10-12
publisher: "arXiv"
link: "http://arxiv.org/abs/1810.05345"
arxiv: "1810.05345"
license: "http://creativecommons.org/licenses/by-sa/4.0/"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes","HACMS demonstrations and transition to deployed systems"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# Time Protection: the Missing OS Abstraction

**Provenance.** v2 HTML, especially threat model and §§5.1–5.4; preprint metadata read. v1/v2 share one arXiv record; bibliographic verification pending.

**Who is behind it.** UNSW/Data61, Adelaide and Birmingham systems/security researchers implementing seL4 time protection.

## Facts

- Kernel cloning reduced a measured x86 channel from 0.79 bits/iteration to "0.6 millibits" (§5.3.1). Original 2018 experiments; sampling cannot prove zero leakage. ^f1
- Protected Haswell L2 retained a "sizeable channel of 50" millibits (§5.3.2/Table 3). Original 2018 result; full flush performed better. ^f2

## Views

- Authors argue for "a better software-hardware contract" (§5.3.2), because undocumented state undermines isolation. ^v1

## Summary

Cache colouring, separate kernel images, targeted state flushing, interrupt partitioning and padded switches close several constructed channels. The residual x86 result prevents a blanket claim. Shared storage isolation and temporal isolation require different tests; deleting files does not reset every shared hardware state.

## Key numbers

- 0.79 bits per 2 ms iteration, or 395 bits/s before cloning (§5.3.1); see f1.
- Protected unpadded switches around 30 μs x86, 27–31 μs Arm (Table 7).

## Methods and limits

Haswell and Cortex-A9 benchmarks, not modern GPU agents or a complete verified cloud stack.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
