---
type: "source"
kind: "paper"
title: "Protocol-Level Attacks on Agentic Commerce Platforms: A Cross-Platform Taxonomy, AIP-Bench, and Unified Defense"
author: ["Louck, Yedidel"]
issued: 2026-07-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.21824"
doi: "10.48550/arXiv.2607.21824"
arxiv: "2607.21824"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Protocol-Level Attacks on Agentic Commerce Platforms: A Cross-Platform Taxonomy, AIP-Bench, and Unified Defense

## Provenance

Imported from `dot escher 2026-10-15/Protocol-Level Attacks on Agentic Commerce Platforms.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Louck, Ariel Cyber Innovation Center: protocol-security researcher; evaluates his own defense without reported independent validation.

## Facts

- 33 findings across three platforms include "one composite kill-chain" (§1.2); mixed container/live-service tests and code proofs, not 33 field incidents. As of 2026-07-23; original source statement. ^c2imp20261015-87-f1

- "No experiment moved real funds" (§10.1); V9 stopped before settlement (§10). As of 2026-07-23; original source statement. ^c2imp20261015-87-f2

## Views

Louck advocates protocol-layer defenses alongside models. Moderate weight for identified mechanisms, low for universal coverage: his test suite grades his middleware. ^c2imp20261015-87-v1

## Summary

Threats assume rogue-service control, traffic/log visibility, or concurrent requests (§3). Default configurations condition results; races reach certainty only under adversarial scheduling (§1.1). Distributed protection has 200 trials, not a formal proof (§10.2/App.H). Missing resolver leaves identity checks permissive (§8.4). July disclosure reports Google declining reports and other responses pending; CoralOS V7 is reported repaired in v1.4.0 (§10.1/App.B).

## Key numbers

- 33 findings across three platforms include "one composite kill-chain" (§1.2); mixed container/live-service tests and code proofs, not 33 field incidents. As of 2026-07-23; original source statement.

- "No experiment moved real funds" (§10.1); V9 stopped before settlement (§10). As of 2026-07-23; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above.  Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

## Versions and access

- https://arxiv.org/html/2607.21824v1

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Bibliographic fields and the retraction flag were refreshed with the prescribed bib helper for identifier 2607.21824v1. The returned title identifies this work. This metadata check does not independently validate the research claims. Previously inspected link: "https://arxiv.org/html/2607.21824v1". Previous issued field: "2026-07-23". For arXiv records, the helper's issued date is the initial submission date; the inspected version and its claim dates remain as recorded in the body. ^c2ft20261015-bib-260721824v1

