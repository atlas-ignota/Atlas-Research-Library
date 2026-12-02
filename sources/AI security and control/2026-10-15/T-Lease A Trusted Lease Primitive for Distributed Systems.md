---
type: "source"
kind: "paper"
title: "T-Lease: A Trusted Lease Primitive for Distributed Systems"
author: ["Trach, Bohdan", "Faqeh, Rasha", "Oleksenko, Oleksii", "Ozga, Wojciech", "Bhatotia, Pramod", "Fetzer, Christof"]
issued: 2021-01-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2101.06485"
arxiv: "2101.06485"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control","Cyber and infrastructure resilience"]
topics: ["Revoking and stopping AI agent workloads"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# T-Lease: A Trusted Lease Primitive for Distributed Systems

## Provenance

Imported from `dot escher 2026-10-15/T-Lease - Lease Validity and Result Release Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Dresden/TUM researchers evaluate their own implementation; DFG/EU funded, not independent validation.

## Facts

- SGX/TSX couples lease checking with result submission in a “single atomic transaction”; submitted messages can still be delayed (§3.2.3). As of 2021-01-16; original source statement. ^c2imp20261015-67-f1

- Clock manipulation retains “high success probability” around 40% slowdown or 45% speedup in their estimator tests (§6.1b, Figure 6). As of 2021-01-16; original source statement. ^c2imp20261015-67-f2

## Views

Library inference: Useful enforced output boundary, not proven process cessation. Correct CPU/ISA and application instrumentation remain assumptions; long-term measurements lack upper bounds (§2.1; §8). ^c2imp20261015-67-v1

## Summary

T-Lease couples a trusted lease check with submission of a computation result, while acknowledging that messages can be delayed afterward. Its clock-manipulation experiment shows why duration and timing assumptions remain material even inside the proposed mechanism. This is evidence about lease validity and result submission, rather than a universal guarantee that no further useful computation or communication occurs after an external requester seeks termination.

## Key numbers

- SGX/TSX couples lease checking with result submission in a “single atomic transaction”; submitted messages can still be delayed (§3.2.3). As of 2021-01-16; original source statement.

- Clock manipulation retains “high success probability” around 40% slowdown or 45% speedup in their estimator tests (§6.1b, Figure 6). As of 2021-01-16; original source statement.

## Methods and limits

SGXv2 Pentium NUC and SGXv1 Xeon E3-1270 v5; estimator tested at 800 MHz/1.5 GHz. Experiments reduce timer interrupts to 100 Hz and use real-time priority (§6). Repetition counts unspecified. Main text, tables and extracted figure labels read; plots/code uninspected. No AI shutdown measured.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above.  Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

## Versions and access

- https://arxiv.org/html/2101.06485v1

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Bibliographic fields and the retraction flag were refreshed with the prescribed bib helper for identifier 2101.06485. The returned title identifies this work. This metadata check does not independently validate the research claims. Previously inspected link: "https://arxiv.org/html/2101.06485v1". Previous issued field: "2021-01-16". For arXiv records, the helper's issued date is the initial submission date; the inspected version and its claim dates remain as recorded in the body. ^c2ft20261015-bib-210106485

