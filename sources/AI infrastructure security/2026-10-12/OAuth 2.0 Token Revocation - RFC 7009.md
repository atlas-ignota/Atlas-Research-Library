---
type: source
kind: standard
title: "OAuth 2.0 Token Revocation"
author: ["Lodderstedt, Torsten", "Dronia, Stefanie", "Scurtescu, Marius"]
issued: 2013-08
publisher: "RFC Editor"
link: "http://dx.doi.org/10.17487/RFC7009"
doi: "10.17487/rfc7009"
report-number: "RFC 7009"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# OAuth 2.0 Token Revocation

**Provenance.** Read RFC §§2–3 after following the revocation paper; identifiers from its citation and RFC page. `bib` (run 2026-10-12) lists only Dronia and Scurtescu as authors; the RFC's own header (rfc-editor.org text, fetched the same day) reads "T. Lodderstedt, Ed.", "S. Dronia", "M. Scurtescu", "August 2013", so the author list keeps Lodderstedt. Published by the RFC Editor for the IETF.

**Who is behind it.** IETF consensus standard; page lists Deutsche Telekom and Google affiliations. Defines protocol semantics rather than service performance.

## Facts

- Revocation can have a "propagation delay" (§2.1, p.4). As of August 2013; original standard. ^f1
- Related-token invalidation depends on "revocation policy" (§2.1, p.4): refresh-token revocation SHOULD invalidate grant-related access tokens when supported; access-token revocation MAY invalidate refresh tokens. Same date; original requirements. ^f2
- Self-contained tokens permit "no further interaction" with the issuer (§3, p.7). Same date; original design description. ^f3

## Views

The IETF describes short lifetimes or backend communication as design options for effective access-token revocation (§3); tradeoffs depend on security requirements. No latency bound. ^v1

## Summary

The revocation endpoint invalidates a credential under issuer policy. Distributed resource servers must learn that state or constrain validity. The protocol does not enumerate jobs or effects previously authorized.

## Key numbers

No universal propagation deadline.

## Methods and limits

Normative requirements; current provider behavior requires its own documentation. Bibliography/retraction check pending.
