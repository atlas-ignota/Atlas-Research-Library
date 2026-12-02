---
type: "source"
kind: "paper"
title: "Formal Security Analysis of Agent Protocol Composition"
author: ["Zheng, Shenghan","Zhang, Qifan","Zhang, Zheng","Li, Haonan","Hauser, Christophe"]
issued: "2026-06-27"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.28690"
doi: "10.48550/arXiv.2606.28690"
arxiv: "2606.28690"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Formal Security Analysis of Agent Protocol Composition

## Provenance

Imported from `dot escher 2026-10-15/Formal Security Analysis of Agent Protocol Composition.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Dartmouth, UC Riverside, Palo Alto Networks and Meta researchers self-evaluate their security-analysis framework; replication unestablished.

## Facts

- Across five protocols, §6.2 reports 35 findings, of which "12 are confirmed by implementation tests". Original, 2026-06-27. As of 2026-06-27; original source statement. ^c2imp20261015-34-f1

- 80 tests include "source/type-level checks", not solely behavioral reproduction (§6.3). Original, 2026-06-27. As of 2026-06-27; original source statement. ^c2imp20261015-34-f2

## Views

Zheng and coauthors favor explicit bridge contracts and enforcement ownership (§10). Moderate design weight; deployment effectiveness unmeasured. ^c2imp20261015-34-v1

## Summary

AgentThread links extracted requirements to TLA+ checks and SDK evidence. Human-supplied sources/adapters and accepted intermediate representations bound automation. TLC uses operation-count bound 12; most composition pairs lack production behavioral bridges. Table 5's specification-only labels conflict with Table 6's BOTH labels for ACP-Client; reconciliation unresolved. Only MUST-backed failures establish nonconformance, unlike recommended or framework-derived safeguards. Abstracted semantic effects omit full model internals. Neither prevalence nor unbounded security follows (§§4–6,9).

## Key numbers

- Across five protocols, §6.2 reports 35 findings, of which "12 are confirmed by implementation tests". Original, 2026-06-27. As of 2026-06-27; original source statement.

- 80 tests include "source/type-level checks", not solely behavioral reproduction (§6.3). Original, 2026-06-27. As of 2026-06-27; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://arxiv.org/html/2606.28690v1
