---
type: "source"
kind: "paper"
title: "PeerReview: Practical Accountability for Distributed Systems"
author: ["Haeberlen, Andreas","Kouznetsov, Petr","Druschel, Peter"]
issued: "2007-10-14"
publisher: "Proceedings of twenty-first ACM SIGOPS symposium on Operating systems principles"
link: "http://dx.doi.org/10.1145/1294261.1294279"
doi: "10.1145/1294261.1294279"
accessed: "2026-10-15"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
container-title: "Proceedings of the 21st ACM Symposium on Operating Systems Principles"
page: "175–188"
edition: "Fourteen-page SOSP 2007 conference paper, not expanded MPI-SWS technical report 2007-003"
reviewed-url: "https://www.sigops.org/s/conferences/sosp/2007/papers/sosp118-haeberlen.pdf"
---

# PeerReview: Practical Accountability for Distributed Systems

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete conference text read; figures and expanded-report proofs unverified.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.sigops.org/s/conferences/sosp/2007/papers/sosp118-haeberlen.pdf>). Bibliographic helper date: 2007-10-14; the supplied draft used 2007. Reviewed edition: Fourteen-page SOSP 2007 conference paper, not expanded MPI-SWS technical report 2007-003.

Full-text restriction: The publication notice restricts republication and redistribution, including "to redistribute to lists" (p.1), without permission or a fee. No full text made.

## Who is behind it
MPI-SWS/Rice authors evaluate their implementation; academic novelty incentives.

## Facts
- Auditors replay signed, cross-checked logs against a "reference implementation", producing independently checkable deviation evidence (§§4.4–4.9). As of 2026-10-15 reading; original source account. ^c2i1209-38-f1
- Three injected censoring ePOST replicas were exposed after their "first incorrect response"; new replicas were restored from archives and subsequent lookups succeeded (§7.2). As of 2026-10-15 reading; original source account. ^c2i1209-38-f2
- Five witnesses per node raised average per-node traffic from 18.0 to "80.5 Kbps" (§7.6); the driving trace covered one day and 25 nodes/users (§7.1). As of 2026-10-15 reading; original source account. ^c2i1209-38-f3
- Detection follows observable effect, "but not before"; missing responses generate suspicion, not necessarily proof (§§1, 3.4). As of 2026-10-15 reading; original source account. ^c2i1209-38-f4

## Methods and limits
Assumes deterministic replay, strong identities, secure cryptography, eventual retransmitted delivery, and a correct member in each node-plus-witness set (§4.3). Ten-second audits were configured, not a measured SLA (§7.1). Log truncation can hide later-arriving evidence (§5.2).

## Views
Authors propose accountability alongside fault tolerance. ^c2i1209-38-v1

## Summary

PeerReview turns deterministic distributed-service behavior into an accountability mechanism using signed logs, cross-checking and witnesses. Deviations from a reference implementation can yield evidence other parties can verify. In an ePOST fault injection, censoring replicas are exposed after replying incorrectly and normal recovery restores service. This supports attribution and recovery alongside fault tolerance, while detection follows observable effects and substantial audit traffic remains a tradeoff.

## Key numbers

- Traffic 18.0→80.5 Kbps with 5 witnesses (§7.6).
- One-day trace,25 nodes/users (§7.1).
- 10-second configured audit period (§7.1), not measured universal SLA.

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Abstract and §§4.4–4.9 and §7.2 fault injection. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

