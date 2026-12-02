---
type: source
kind: paper
title: "Runtime Authorization for Resources Acquired by AI Agents"
author: ["Zhu, Genliang", "Wang, Chu"]
issued: 2026-09-13
version-issued: 2026-09-18
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.14744"
arxiv: "2609.14744"
version: "v2"
accessed: 2026-10-22
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1 (imported escher dot)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-origin: "dot escher 2026-10-22/Runtime Authorization for Resources Acquired by AI Agents.md"
---

# Runtime Authorization for Resources Acquired by AI Agents

## Provenance

Imported Escher draft. Parallel reader inspected original [v2 HTML](https://arxiv.org/html/2609.14744v2) and relevant table alignment; importer reviewed quoted source passages. Bib helper verifies initial September 13 issue; HTML explicitly dates v2 September 18, retained separately. Selected design/results/assurance sections read; proofs and artifacts not reproduced.

## Who is behind it

Accentrust-affiliated authors also list Georgia Tech/UIUC; they evaluate their own design, without independent deployment audit.

## Facts

- As reported September 18, 2026; original design separates acquisition from permission to use resolved resources: "post-fulfillment activation gap" (§1.1). ^f1
- As reported September 18, 2026; original staged local tests: 2/2 benign paths completed; 16/16 unsafe attempts added zero unauthorized Docker start requests. This is "broker-side pre-dispatch mediation" (§6.4; §8.3, Table 7), not engine-internal finality. ^f2

## Views

- Authors condition authorization guarantees on complete mediation, trustworthy resolution/identity and state/effect assumptions (§§3.3, 10). ^v1

## Summary

The design gates resource activation after fulfillment. Local test evidence concerns requested/completed operations across a broker boundary; it does not establish production shutdown or Docker-internal atomicity.

## Key numbers

- Eighteen staged logical cases: two benign and sixteen unsafe attempts (§8.3).

## Methods and limits

- Deterministic client calls, without model-driven sessions or production deployment. Broker and Docker retain separate durability domains (§§7.2, 10).
