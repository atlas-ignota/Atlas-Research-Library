---
type: source
kind: standard
title: "Evidence Record Syntax (ERS)"
author: ["Gondrom, T.", "Brandner, R.", "Pordesch, U."]
issued: 2007-08
publisher: "RFC Editor"
link: "http://dx.doi.org/10.17487/RFC4998"
doi: "10.17487/rfc4998"
report-number: "RFC 4998"
accessed: 2026-10-15
license: "IETF Trust reproduction provisions; copyright statement retained in full text"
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

# Evidence Record Syntax (ERS)

**Provenance.** Original RFC; introduction, archive timestamp overview and security considerations read from fetched text. DOI helper verified bibliography. Detailed ASN.1 and algorithms were retained in full text but not independently implemented or validated.

**Who is behind it.** IETF Standards Track archival specification. Authors' organizations in the RFC are Open Text and Fraunhofer SIT; it specifies preservation evidence rather than auditing any incident operator.

## Facts

- Evidence records cover data of any format and can be stored separately from the data: "stored separately from the archived data" (§1.1, p.3). As of August 2007; original architecture. ^f1
- A Merkle tree batches many objects under one timestamp: "A timestamp is requested only for the root hash" (§1.2, p.4). Same version; original mechanism. Reduced paths permit proof for an individual item. ^f2
- Renewal must precede loss of cryptographic assurance: "Archive Timestamps have to be renewed" (§1.2, p.4). Same version; original requirement. Timestamp renewal differs from hash-tree renewal; the latter needs the archived data again (§1.2, pp.4–5). ^f3

## Views

- The authors recommend at least two redundant evidence records using different hash algorithms and different TSAs/signature algorithms to reduce retrospective trust and algorithm failures (§7, pp.22–23). Reasoning: the same algorithm failure can invalidate many authorities together; no measured failure probabilities supplied. ^v1

## Summary

An incident evidence bundle may need to remain checkable long after the original investigation. ERS provides a format for carrying archive timestamps and their renewals without putting the evidence itself in a public log. It can bind an image, its acquisition manifest, signatures and related objects together, while allowing selective verification with a reduced hash path.

Preservation is active work. A custodian must monitor algorithm suitability, certificate validity and authority compromise, preserve validation collateral, and renew proofs in time. Rehashing after a hash-tree algorithm is already broken cannot simply recreate earlier assurance. Renewing only the timestamp is insufficient when the object-binding hash itself becomes insecure.

ERS proves prior existence and continued integrity under its trust assumptions. It supplies no guarantee that the original collection covered every deployment, action or copy, and contains no empirical AI/cyber incident review.

## Key numbers

- The motivation includes archival needs of 30 years or more (§1.1, p.3), an example requirement rather than a tested duration.
- Two redundant evidence records are recommended in §7; this is risk reduction guidance, not a reliability measurement.

## Methods and limits

Standards design. Long-term archive access protocol and out-of-band monitoring of cryptographic weaknesses are outside this specification (§§1.1–1.2). Confidentiality and evidence availability require separate arrangements.
