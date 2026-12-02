---
type: source
kind: paper
title: "Closing the Loop: An Access-Control Architecture for Automated, Anomaly-Driven Network Revocation in IoT Deployments"
author: ["Korkmaz, Muhammet Emir", "Bicakci, Kemal", "Uzunay, Yusuf"]
issued: 2026-07-13
publisher: "arXiv"
edition: "arXiv:2607.11649v1"
arxiv: "2607.11649"
doi: "10.48550/arXiv.2607.11649"
license: "CC BY 4.0"
link: "http://arxiv.org/abs/2607.11649"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Revoking and stopping AI agent workloads"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Closing the Loop - Anomaly-Driven Network Revocation in IoT Deployments.md"
---

# Closing the Loop: An Access-Control Architecture for Automated, Anomaly-Driven Network Revocation in IoT Deployments

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Complete arXiv v1 text and registry read; final venue unverified.

The importer checked facts f1 and f4 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://arxiv.org/html/2607.11649v1). Bibliography verified with the library bib helper using `2607.11649`; identifier lookup and retraction flag succeeded.

## Who is behind it
Securify-affiliated researchers evaluate their own IoT access-control implementation. They have protocol and deployment expertise and an interest in demonstrating feasibility.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Four response trials: alert-onset→CoA exchange "completion" averaged 335.8 ms (319–372); authors infer eviction from Disconnect-ACK, without separate packet-cessation measurement (§VII-B, Table III). Source as of 2026-07-13. ^f1
- Concurrent certificate-revocation "HTTP round-trip" averaged 111.5 ms, not CRL-propagation/restart completion (§VII-B, Table III). Do not add these intervals. Source as of 2026-07-13. ^f2
- All four subsequent reconnects were "rejected", confirmed through RADIUS logs (§VII-B, final paragraph). Source as of 2026-07-13. ^f3
- Configuration reload failed to refresh the CRL’s "in-memory copy"; full restart was required (§V-C, paragraph 3). Source as of 2026-07-13. ^f4
- Minute-scale gating requires "three consecutive anomalous windows" before alert-onset (§IV-F, paragraph 4), outside the response timer. Source as of 2026-07-13. ^f5

## Views
Securify-affiliated developers argue existing protocols close detection-to-enforcement gaps (§X). Their implementation interest favors feasibility; four trials support bounded operation, not general reliability. ^v1

## Summary
The prototype connects anomaly alerts to network access revocation using existing protocols. Its measured response interval ends at acknowledgement, while detection gating and certificate-revocation propagation have different clocks. Reconnect rejection adds a separate enforcement observation. These results establish bounded network-membership behavior and expose a restart dependency, without demonstrating packet cessation or termination of a workload.

## Key numbers and locations
- Four response trials: 335.8 ms mean, 319–372 ms range; concurrent HTTP revocation round-trip 111.5 ms (§VII-B, Table III; f 1–f 2).

## Methods and limits
Single Raspberry Pi; separate detection evaluation: 24 scenarios, 137 benign/118 attack windows (§§VI-D, IX). No adaptive-adversary evaluation; no replication performed; figures uninspected. Abstract/conclusion imply sequential intervals, unlike §VII-B.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f4 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
