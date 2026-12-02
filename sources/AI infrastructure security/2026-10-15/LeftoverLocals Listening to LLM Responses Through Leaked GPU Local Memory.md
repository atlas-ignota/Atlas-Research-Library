---
type: "source"
kind: "paper"
title: "LeftoverLocals: Listening to LLM Responses Through Leaked GPU Local Memory"
author: ["Sorensen, Tyler","Khlaaf, Heidy"]
issued: "2024-01-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2401.16603"
doi: "10.48550/arXiv.2401.16603"
arxiv: "2401.16603"
accessed: "2026-10-15"
license: "CC BY4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# LeftoverLocals: Listening to LLM Responses Through Leaked GPU Local Memory

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Read complete [v1](https://arxiv.org/html/2401.16603v1), an author-port of the [January 16 blog](https://blog.trailofbits.com/2024/01/16/leftoverlocals-listening-to-llm-responses-through-leaked-gpu-local-memory/): one work. Only v1 listed; January 29 header versus February 1 introduction. Historical patch statements only.

**Who is behind it.** Trail of Bits; University of California,Santa Cruz. Trail of Bits researchers; Sorensen also UCSC faculty. Relevant GPU/assurance expertise, consultancy incentives; not independent replication.

## Facts

- Requires another application/app/user on a shared machine with ability to run GPU compute applications;this is not a demonstrated remote-only compromise. Source text: "co-resident exploit" (§2.1,Exploitation requirements). source edition 2024-01-29; original documented statement; checked 2026-10-15. ^c2i-20261015-176-f1
- The demonstration replaces llama.cpp's multiplication with authors' implementation;it also assumes model fingerprinting and obtainable open weights. Source text: "we replace the llama.cpp matrix-vector multiplication" (§5,LLM demonstration,paragraph before Step1). source edition 2024-01-29; original documented statement; checked 2026-10-15. ^c2i-20261015-176-f2

## Views

- Sorensen and Khlaaf recommend atomic clearing and stronger specifications (§§6,9): credible mechanism guidance, not fleet assurance. ^c2i-20261015-176-v1

## Summary

Residual-memory disclosure crosses process/container boundaries. LLM demonstration assumes obtainable open weights, not complete weight extraction.

## Key numbers

No independently checked quantitative outcome is established by these two passages.

## Methods and limits

Canary tests plus modified LLM demonstration. No token-accuracy denominator; commercial-cloud exposure unresolved; browser-mediated compromise not demonstrated (§6). No current patch assessment.

Read co-residence assumptions,modified-application boundary and paper/blog identity;historical findings only,no current patch assessment.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No correction to checked facts. Introduction explicitly calls the paper a direct author port of the January16Trail of Bits blog;list as another version of one work.

## Versions and access

- https://arxiv.org/abs/2401.16603
- https://arxiv.org/html/2401.16603

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

Imported from `dot escher 2026-10-15/LeftoverLocals - GPU Local Memory Isolation and LLM Demonstration Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

### Facts checked in this import

- Requires shared-machine GPU access: "co-resident exploit" (§2.1). As of 2024-01-29; original source statement. ^c2imp20261015-46-f1

- Modified application: "we replace the llama.cpp matrix-vector multiplication" (§5). As of 2024-01-29; original source statement. ^c2imp20261015-46-f2

### Source check

Primary passage checks completed for the two Facts below. 

### Versions and access

- https://arxiv.org/abs/2401.16603
- https://arxiv.org/html/2401.16603

## 2026-10-17 — codex-1 — gpt-6

**Provenance.** Read the January 16, 2024 discoverer blog's disclosure and patch-status passages; same work as the existing arXiv author port. No new bibliography lookup needed for this version-only addition.

- Discoverers report “working with CERT Coordination Center” since September 2023 (opening disclosure account). Original participant corroboration, 2024-01-16; it predates AISIRT's November launch. ^c1-20261017-f3
- The January 10 retest appeared patched on an A12 iPad but remained vulnerable on an M2 MacBook Air; the authors say they were “not been notified of the specific patches” (Apple paragraph, grammatical fragment copied exactly). Original historical observation and visibility limit, not current device status. ^c1-20261017-f4

The opening says Apple replied January 13, while a later disclosure section says Apple had not engaged; retain this internal edition inconsistency rather than treating the latter as a final status. [[LeftoverLocals - CERT vulnerability note 446598]] supplies dated vendor records. Other version: https://blog.trailofbits.com/2024/01/16/leftoverlocals-listening-to-llm-responses-through-leaked-gpu-local-memory/ .
