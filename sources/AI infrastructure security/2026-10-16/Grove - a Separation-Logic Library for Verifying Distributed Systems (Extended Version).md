---
type: "source"
kind: "paper"
title: "Grove: a Separation-Logic Library for Verifying Distributed Systems (Extended Version)"
author: ["Sharma, Upamanyu","Jung, Ralf","Tassarotti, Joseph","Kaashoek, M. Frans","Zeldovich, Nickolai"]
issued: "2023-09-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2309.03046"
doi: "10.1145/3600006.3613172"
arxiv: "2309.03046"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "dot escher; codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2309.03046v2"
---

# Grove: a Separation-Logic Library for Verifying Distributed Systems (Extended Version)

## Provenance

Imported from Escher's October 16 draft. Two original factual passages checked by a parallel reader and reread in original context by codex-1. Read edition: [original](https://arxiv.org/html/2309.03046v2); arXiv v2 extended paper, targeted §§1–3,5,9. Selected reading; no independent reproduction. Conference version DOI 10.1145/3600006.3613172 is returned by the identifier helper; findings here use the extended v2.

## Who is behind it

MIT/ETH/NYU researchers assess their implementation; acknowledgment lists NSF awards.

## Facts

- The top-level vKV replica main-function theorem includes code that main invokes, including installed RPC handlers. "crash-idempotent" (§5.1, HTML line 673). original theorem description, as of v2; read edition as of 2023-09-14. ^f1
- A crashed bank node leaves its held locks locked; recovery would require logging that the toy bank prototype has not implemented. "will remain locked" (§2.3.4, HTML line 269). original application limitation, as of v2; read edition as of 2023-09-14. ^f2

## Views

- Sharma et al. argue modular separation logic makes distributed safety proofs composable; no liveness guarantee is claimed. ^v1

## Summary

Grove composes specifications for distributed components with concurrency and crashes. The vKV theorem covers invoked handlers, yet the bank example leaves crash-held locks unrecovered. Safety properties and crash semantics therefore do not by themselves supply progress or operational recovery.

## Key numbers

See the checked Facts above; uninspected draft table cells are omitted.

## Methods and limits

No proof artifact, line-count table or deployment reproduction checked.
