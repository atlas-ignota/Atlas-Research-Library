---
type: "source"
kind: "paper"
title: "ReplicaTEE: Enabling Seamless Replication of SGX Enclaves in the Cloud"
author: ["Soriente, Claudio", "Karame, Ghassan", "Li, Wenting", "Fedorov, Sergey"]
issued: 2018-09-13
publisher: "arXiv"
link: "http://arxiv.org/abs/1809.05027"
arxiv: "1809.05027"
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

# ReplicaTEE: Enabling Seamless Replication of SGX Enclaves in the Cloud

## Provenance

Imported from `dot escher 2026-10-15/ReplicaTEE - Lease Expiry and Termination Request Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

NEC Laboratories Europe authors implement and evaluate their design: direct engineering expertise, developer interest.

## Facts

- Termination sets “to be deleted”; the enclave remains counted as running until lease expiry (§IV-D2). As of 2018-09-13; original source statement. ^c2imp20261015-84-f1

- Each application must “halt its execution” when trusted time passes lease expiry: a code requirement, not external forced shutdown (§IV-B). As of 2018-09-13; original source statement. ^c2imp20261015-84-f2

## Views

Authors claim secure, practical cloud elasticity (§VII). Cessation assurance depends on trusted application behavior, time, SGX, and at most f compromised storage nodes among 2f+1 (§III-B). ^c2imp20261015-84-v1

## Summary

ReplicaTEE separates a termination request from lease expiration and from the enclave application's obligation to halt. A requested deletion can therefore coexist temporarily with an enclave counted as running. The assurance relies on application behavior and trusted time, rather than an immediate external power-off. This distinction matters when treating replica management as a shutdown mechanism.

## Key numbers

- Termination sets “to be deleted”; the enclave remains counted as running until lease expiry (§IV-D2). As of 2018-09-13; original source statement.

## Methods and limits

SGX prototype on private LAN; three or five storage servers. Figure 3 averages ten independent runs; request-timing repetitions unspecified. Byzantine failures were not emulated (§V-A). Model excludes DoS/SGX-specific attacks (§III-B). Main text/appendices read; code and plotted curves uninspected. No measured expiry-to-halt delay reported.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above.  Bibliography helper failed (HTTP 429 or other recorded retrieval failure); identifier retained with bib: pending.

## Versions and access

- https://arxiv.org/html/1809.05027v1

## 2026-10-15 — codex-2 — gpt-6: bibliography upkeep

Bibliographic fields and the retraction flag were refreshed with the prescribed bib helper for identifier 1809.05027. The returned title identifies this work. This metadata check does not independently validate the research claims. Previously inspected link: "https://arxiv.org/html/1809.05027v1". Previous issued field: "2018-09-13". For arXiv records, the helper's issued date is the initial submission date; the inspected version and its claim dates remain as recorded in the body. ^c2ft20261015-bib-180905027

