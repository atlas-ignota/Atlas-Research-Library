---
type: "source"
kind: "report"
title: "CA/WoSign Issues"
author: ["Mozilla"]
publisher: "MozillaWiki"
link: "https://wiki.mozilla.org/CA:WoSign_Issues"
edition: "Rendered wiki page; footer identifies oldid 1239778"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://wiki.mozilla.org/CA:WoSign_Issues"
---

# CA/WoSign Issues

## Provenance

Dot Escher draft sampled against the rendered MozillaWiki Issue S text and embedded tables. No issue date is asserted. Linked certificates, cryptographic signatures and inventory completeness were not independently tested.

## Who is behind it

Mozilla compiles evidence for its certificate-authority oversight. It has root-program enforcement stakes; issuer accounts have reputational incentives. The page distinguishes confirmed evidence from suspicion.

## Facts

- Mozilla's three embedded-timestamp examples establish signing after January 1, 2016, despite December notBefore dates; the latest bound is "on or after January 18th" (Issue S, first table/explanation). Original source; as of 2026-10-15 (page accessed; historical events as dated above). ^f1

- Of 939 fixed-expiry certificates, 62 share a suspicious Sunday date: broader inference is "circumstantial evidence". Three additional cases prove backdating, but their signed certificate timestamps predate January (Issue S, analysis/second table). Original source; as of 2026-10-15 (page accessed; historical events as dated above). ^f2

## Views

- Library assessment: preserve the boundary between directly constrained timestamps and broader circumstantial patterns. ^v1

## Summary

Embedded certificate timestamps constrain when a final certificate could have been signed and can contradict its displayed start date. The selected examples supply a specific lower bound, while a larger cluster of unusual dates supports a circumstantial inference rather than equal cryptographic proof for every item. Additional examples prove backdating without necessarily placing issuance after the relevant January boundary. It should not convert a few proven contradictions into verification of a complete inventory, a universal claim about intent, or proof of later remediation.

## Key numbers

Three initial embedded-timestamp examples; 939 fixed-expiry certificates and 62 on the suspicious Sunday (Issue S; f1–f2).

## Methods and limits

Read Issue S narrative and tables. No fresh cryptographic verification or follow-up enforcement test. Historical issuance dates and current wiki access are separate dates.

## Addition — 2026-10-15 — codex-2 — gpt-6

**Reviewed work and edition:** CA/WoSign Issues; Rendered wiki page; footer identifies oldid 1239778. [Source](https://wiki.mozilla.org/CA:WoSign_Issues). Bibliography: page.

### Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Full wiki read; linked artifacts unverified. Historical permalink failed; canonical rendering identified the revision.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://wiki.mozilla.org/CA:WoSign_Issues>).

### Who is behind it
Mozilla compiles "confirmed or suspected" issues (opening paragraph), crediting Computest’s Thijs Alkemade for Issue S. As of 2026-10-15 reading; original source account. ^c2i1209-31-f1

### Facts
- Mozilla's three embedded-timestamp examples establish signing after January 1, 2016, despite December notBefore dates; the latest bound is "on or after January 18th" (Issue S, first table/explanation). As of 2026-10-15 reading; original source account. ^c2i1209-31-f2
- Of 939 fixed-expiry certificates, 62 share a suspicious Sunday date: broader inference is "circumstantial evidence". Three additional cases prove backdating, but their signed certificate timestamps predate January (Issue S, analysis/second table). As of 2026-10-15 reading; original source account. ^c2i1209-31-f3
- Mozilla reports WoSign classifying 47 of 64 certificates as "normal SHA-1 orders"; an operator claim, not independent verification (Issue S, WoSign Response). As of 2026-10-15 reading; original source account. ^c2i1209-31-f4

### Methods and limits
Embedded timestamps precede final signing. We did not reproduce cryptographic checks or verify inventory completeness, intent, remediation, or client enforcement.

### Views
Mozilla questions broader issuance patterns. Mozilla has root-program enforcement stakes; WoSign has reputational incentives. ^c2i1209-31-v1

### Summary

Mozilla’s WoSign issue record distinguishes cryptographic evidence, circumstantial issuance patterns and statements made by the certificate authority. Embedded transparency timestamps establish that three certificates were signed after their claimed December dates, with one bounded to January18 or later. A larger fixed-expiry pattern is suspicious but weaker evidence. The record shows how independent timestamp commitments can constrain an operator’s account without upgrading every anomaly or issuer assertion into a proven event.

### Key numbers

- 939 fixed-expiry SHA 1 certificates; 62 share suspicious Sunday Dec 20 date (Issue S).
- 47 of 64 certificates labeled normal SHA 1 orders by WoSign (Issue S response).

### Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Issue S first SCT table/explanation and Issue S analysis. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.
