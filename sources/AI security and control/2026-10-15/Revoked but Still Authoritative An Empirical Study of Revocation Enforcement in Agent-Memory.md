---
type: "source"
kind: "paper"
title: "Revoked but Still Authoritative: An Empirical Study of Revocation Enforcement in Agent-Memory Systems"
author: ["Shen, Yi Ting", "Toyoda, Kentaroh", "Leung, Alex"]
issued: 2026-09-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.08258"
arxiv: "2609.08258"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Revoked but Still Authoritative: An Empirical Study of Revocation Enforcement in Agent-Memory Systems

## Provenance

Imported from `dot escher 2026-10-15/Revoked but Still Authoritative - Memory Revocation Enforcement.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Vulcan Research/AIFT authors built the evaluated guard: hands-on expertise, developer interest; independent validation unverified.

## Facts

- Direct-insertion unsafe choices total 699/1,620: Graphiti default 358/810; mem0 with expiry filtering disabled 341/810. The “shipped filter we disable” qualification matters; store-level filtering yields 0/1,620 (§4.1, Table 6; §B.3). As of 2026-09-08; original source statement. ^c2imp20261015-81-f1

- Under indirect insertion, “revocation is never recorded”: cognee, langmem and mem0 each mark 0/9 scenarios, despite retaining both policies (§4.1). As of 2026-09-08; original source statement. ^c2imp20261015-81-f2

## Views

Authors prioritize retrieval-time validity over provenance (§6). Weight as configuration-specific evidence, not five-default failure or universal guard success. ^c2imp20261015-81-v1

## Summary

The memory-system study distinguishes recording a revocation, exposing that status to the application and enforcing it during retrieval. Some apparent failures depend on an intentionally disabled shipped filter, whereas indirect-insertion tests can fail earlier by never recording revocation. Those conditions should accompany comparisons among systems. Returning both old and replacement policies is not evidence that the old policy has ceased to influence the agent.

## Key numbers

- Direct-insertion unsafe choices total 699/1,620: Graphiti default 358/810; mem0 with expiry filtering disabled 341/810. The “shipped filter we disable” qualification matters; store-level filtering yields 0/1,620 (§4.1, Table 6; §B.3). As of 2026-09-08; original source statement.

- Under indirect insertion, “revocation is never recorded”: cognee, langmem and mem0 each mark 0/9 scenarios, despite retaining both policies (§4.1). As of 2026-09-08; original source statement.

## Methods and limits

Five systems; nine models; eight policy scenarios plus one directive; ten trials per model/scenario/condition. Main experiment scores single-read choices in seeded stores, not executed harm. Appendix C uses Graphiti only and decoy tools. Main text/appendices read; code uninspected.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above.  Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

## Versions and access

- https://arxiv.org/html/2609.08258v1

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Bibliographic fields and the retraction flag were refreshed with the prescribed bib helper for identifier 2609.08258. The returned title identifies this work. This metadata check does not independently validate the research claims. Previously inspected link: "https://arxiv.org/html/2609.08258v1". Previous issued field: "2026-09-08". For arXiv records, the helper's issued date is the initial submission date; the inspected version and its claim dates remain as recorded in the body. ^c2ft20261015-bib-260908258

