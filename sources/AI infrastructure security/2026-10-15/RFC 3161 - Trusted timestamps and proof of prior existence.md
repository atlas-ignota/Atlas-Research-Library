---
type: source
kind: standard
title: "Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP)"
author: ["Adams, C.", "Cain, P.", "Pinkas, D.", "Zuccherato, R."]
issued: 2001-08
publisher: "RFC Editor"
link: "http://dx.doi.org/10.17487/RFC3161"
doi: "10.17487/rfc3161"
report-number: "RFC 3161"
accessed: 2026-10-15
license: "Internet Society reproduction permission; full copyright statement retained in full text"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP)

**Provenance.** Original RFC, fetched from RFC Editor and read for §§1–2 and security considerations; bibliography verified with the DOI helper. This note concerns the original protocol, not a claim that its historical example algorithms remain suitable.

**Who is behind it.** IETF Standards Track specification, with authors at Entrust, BBN and Integris. A timestamp authority is a trust dependency; a provider can operate an internal TSA, so the protocol alone does not create institutional independence.

## Facts

- A timestamp supports proof a datum existed earlier: "existed before a particular time" (§1, pp.1–2). As of the August 2001 specification; original protocol semantics, not a measurement of an incident. ^f1
- The TSA timestamps a hash and must "not to examine the imprint" beyond the specified length check (§2.1, p.3). Same version; original requirement. The token therefore does not certify the meaning or truth of the submitted record. ^f2
- Requester identity is not validated by this protocol: "alternate identification /authentication means have to be used" (§2.4.1, p.6). Same version; original requirement. Evidence authorship needs a separate signature or authenticated process. ^f3
- A verifier checks the signature, imprint, algorithm, certificate identity and response timeliness; a nonce can support the latter (§2.2, pp.3–4). Exact requirement: "If any of the verifications above fails, the TimeStampToken SHALL be rejected." Same version; original. ^f4

## Views

- The authors present timestamping as a building block for nonrepudiation and transaction logs, while leaving overall TSA operating assurance to published policies and client judgment (§1). No empirical incident assurance or quantified confidence is supplied. ^v1

## Summary

A responder can hash a collected image, action transcript or evidence manifest and obtain a signed time token from a separately governed TSA. Later reviewers can recompute the hash and verify the token and certificate chain. This supplies an upper bound on when those particular bytes existed. It does not establish when the event described in them occurred, whether collection was complete, or whether the responder really performed the claimed action.

The issuer's clock and key remain critical. The record and verification collateral must survive alongside the token. Timestamping a fabricated incident narrative still gives a valid timestamp on a fabrication.

## Key numbers

- No incident sample, capture-recall result or operational throughput benchmark. `genTime` and optional `accuracy` describe timestamp generation time and uncertainty (§2.4.2, pp.8–10); do not substitute an assumed universal precision.

## Methods and limits

Protocol and validation requirements, not an empirical evaluation. §§1–2 separate trusted time, data imprint and requester identity. Long-term cryptographic renewal is addressed separately in [[RFC 4998 - Long-term evidence records and renewal]].
