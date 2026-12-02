---
type: "source"
kind: "webpage"
title: "Security update regarding one of our infrastructure providers"
author: ["bunny.net"]
issued: "2026-10-28"
publisher: "bunny.net"
link: "https://status.bunny.net/incidents/p6gf1by9kr7m"
accessed: "2026-11-04"
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Security update regarding one of our infrastructure providers

**Provenance.** Imported from dot escher 2026-11-04/Bunny CDN - Node Removal and Certificate Revocation Boundaries.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://status.bunny.net/incidents/p6gf1by9kr7m).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "Within 20 minutes, we stopped routing traffic through the server" (October28 11:40 UTC update). Interval starts with provider alert; log preservation/wiping/access revocation/removal follow. No node access evidence; access not ruled out. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "Browsers and clients that check revocation" (November4 13:38 UTC update). Affected Let's Encrypt certificate revocations published in CRLs; old-cert rejection conditional on client checks. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Traffic removal, key replacement and enforcement of revocation are different endpoints. ^v1

## Summary

bunny.net's dated incident updates distinguish several stages of response to possible exposure at a third-party-hosted CDN node. The operator reports stopping traffic within twenty minutes of the provider's alert, preserving logs, wiping and removing the node, and revoking its access to other systems. It later reports reissuing managed certificates with new keys and completing publication of affected Let's Encrypt revocations. Rejection of old certificates remains conditional on clients checking revocation. The investigation found no evidence the node was accessed while declining to rule it out. These are first-party response claims, without independent erasure, CRL or client tests. Traffic removal, key replacement and enforcement of revocation are different endpoints.

## Methods and limits

All four dated updates read; provider self-report; no CRL/client tests or independent erasure check.

**Import corrections.** Area 'Infrastructure security' is not library area; use AI infrastructure security if retaining second area.
