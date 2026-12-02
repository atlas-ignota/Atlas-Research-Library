---
type: source
kind: standard
title: "Signed Syslog Messages"
author: ["Kelsey, J.", "Callas, J.", "Clemm, A."]
issued: 2010-05
publisher: "RFC Editor"
link: "http://dx.doi.org/10.17487/RFC5848"
doi: "10.17487/rfc5848"
report-number: "RFC 5848"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Signed Syslog Messages

**Provenance.** Original RFC fetched from RFC Editor. Delegated reader examined §§1, 4.2.3, 6, verification discussion and §8 security considerations; DOI helper verified bibliography.

**Who is behind it.** IETF Standards Track specification; authors at NIST, PGP Corporation and Cisco Systems. Protocol requirements, not an independent evaluation of any responder or collector.

## Facts

- Signature blocks cover transmitted-message hashes, supporting later authentication, replay checks, ordering and gap identification (§1, p.4); the abstract calls this "origin authentication". As of May 2010; original specified capability, bounded by the signing metadata and key authentication. ^f1
- Signing-key control limits assurance: "Any party that controls a private key can sign anything it pleases." (§8.1, p.32). Same version; original explicit limitation. ^f2
- Loss detection concerns "messages sent by the originator but not received by the collector" (§8.5, p.34). Same version; original boundary. This does not establish that applications generated records for all relevant events. ^f3

## Views

- The authors require attention to signature grouping and collector filtering (§4.2.3, pp.12–13), authenticated key distribution (§8.9), and missing signature/certificate blocks (§6). These determine what a reviewer can distinguish from actual message loss; no quantitative field confidence supplied. ^v1

## Summary

Signed syslog gives a standards-based route for independently checking retained logging messages and their transmission order, even after collection. A reviewer needs the messages, detached signing blocks, intended grouping policy and an authenticated binding between key and originator.

The guarantee is narrower than complete incident observation. Missing messages may be detectable when later signing metadata survives, but filtering can look like loss without configuration knowledge. Messages that were never generated or never included by a signer leave a different gap. This RFC does not itself provide the evolving-key deletion guarantee of [[Secure audit logs to support computer forensics]].

## Key numbers

- No real incident sample, measured operational loss rate or independently validated response outcome reported in the sections read.

## Methods and limits

Protocol and threat analysis. Signing-key compromise permits forgery; missing metadata prevents or delays verification. TLS transport alone does not eliminate application-level loss (§8.5). No actual incident account was adjudicated here.
