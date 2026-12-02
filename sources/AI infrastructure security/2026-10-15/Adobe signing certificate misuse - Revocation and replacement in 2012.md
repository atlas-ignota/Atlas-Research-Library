---
type: "source"
kind: "report"
title: "Security Advisory: Revocation of Adobe code signing certificate"
author: ["Adobe"]
issued: "2012-09-27"
publisher: "Adobe"
link: "https://www.adobe.com/support/security/advisories/apsa12-01.html"
report-number: "APSA12-01"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Security Advisory: Revocation of Adobe code signing certificate

## Provenance

Original Adobe advisory, released September 27 and updated October 4, 2012; read Summary, Details, affected-products guidance and dates. The helper HTML title misleadingly mentions Photoshop CS5; the actual body is the certificate-revocation advisory. The linked explanatory Adobe blog was unavailable, so this note does not reconstruct the theft mechanism from secondary accounts.

## Who is behind it

Adobe reports abuse of its own signing identity, with operational knowledge and incentives to minimize perceived customer impact. It supplies certificate identifiers, malicious-file hashes and signing timestamps, but no external forensic report.

## Facts

- Adobe reported two malicious utilities apparently signed with its certificate: "two malicious utilities from a single source" (Details). This establishes signing misuse, not necessarily extraction of the private key. Original vendor finding; as of October 4, 2012. ^f1

- The disclosed malicious signatures were timestamped July 25–26, 2012; one entry says "Signature timestamp: Thursday, July 26, 2012 8:44:40 PM PDT" (Details, PwDump7.exe). These are signing timestamps, not theft/discovery dates. Original sample metadata; as of October 4, 2012. ^f2

- The advisory says Adobe "revoked the certificate on October 4" for software signed after July 10, 2012, 00:00 GMT (Summary). Release date was September 27. Original response report; as of October 4, 2012. ^f3

- Adobe reported "updates signed using a new digital certificate for all affected products" (Summary). This is vendor publication of replacements, not measured customer uptake. Original statement; as of October 4, 2012. ^f4

## Views

Adobe assessed that most customers would not be affected, but some administrators in managed Windows environments needed action (Affected software versions). This is vendor scoping, without a measured denominator or quantified confidence. ^v1

## Summary

Adobe disclosed signing misuse, published certificate and malicious-file identifiers, revoked the abused identity and supplied newly signed product updates. Its seven-day public-warning-to-revocation interval illustrates coordinated withdrawal and replacement. The revocation cutoff predates the disclosed malicious signatures; the cutoff determines which historical signatures are rejected and must not be mistaken for the date on which defenders distributed the revocation.

The source does not disclose when access was first lost, when Adobe discovered it, or whether the attacker ever obtained the private key. Contemporary descriptions of a compromised build/signing workflow therefore cannot be promoted to a verified key-theft finding from this advisory alone. Nor does the advisory demonstrate that every client retrieved the CRL or installed replacements.

This is useful as a signing-authority misuse comparator. Sharing actionable identifiers and preparing replacement artifacts can limit impersonation and workflow disruption after a secret-dependent trust mechanism has failed. Neither a new certificate nor a backdated cutoff removes the attacker’s knowledge or any code already copied.

## Key numbers

- Seven calendar days from September 27 public advisory to October 4 reported revocation (f3).

- July 25–26 malicious-signature timestamps precede the September 27 advisory by 64–63 calendar days; no discovery-latency inference follows (f2).

- July 10, 00:00 GMT is the effective signature cutoff, not the October 4 revocation-publication date (f3).

## Methods and limits

Original advisory, not complete incident chronology. Discovery date, signing-infrastructure compromise mechanism, private-key extraction and end-client enforcement are unknown here.
