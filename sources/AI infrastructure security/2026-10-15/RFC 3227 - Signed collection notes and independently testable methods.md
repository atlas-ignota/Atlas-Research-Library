---
type: source
kind: standard
title: "Guidelines for Evidence Collection and Archiving"
author: ["Brezinski, D.", "Killalea, T."]
issued: 2002-02
publisher: "RFC Editor"
link: "http://dx.doi.org/10.17487/RFC3227"
doi: "10.17487/rfc3227"
report-number: "RFC 3227; BCP 55"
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

# Guidelines for Evidence Collection and Archiving

**Provenance.** Original Best Current Practice RFC, fetched and read in full. Found while tracing standards for proving what incident responders collected and changed; DOI helper verified bibliography.

**Who is behind it.** Brezinski is listed at In-Q-Tel and Killalea at neart.org. IETF operational guidance rather than a controlled validation study or a universal legal admissibility rule.

## Facts

- The guidance calls for detailed timed notes and an automatic transcript stored away from evidence media: "Notes and print-outs should be signed and dated." (§2, p.3). As of February 2002; original recommendation, not observed adoption. ^f1
- It requires documenting UTC/local-time interpretation and clock drift (§2 p.3; §3.2 p.6): "Record the extent of the system's clock drift." Same version; original guidance for reconciling records. ^f2
- It explicitly anticipates external challenge: "have those methods tested by independent experts" (§3.1, p.6). Same version; original guidance. Reproducibility concerns collection methods, not a guarantee every live-system state can be recreated. ^f3
- Chain-of-custody records identify discovery, collection, examination, custody periods, storage and transfers (§4.1, p.7): "everything that happened to it." Same version; original guidance. ^f4
- Trusted tools do not remove a compromised-kernel risk: "your tools might not be giving you a full picture" (§5, p.8). Same version; original limitation. ^f5

## Views

- The authors recommend minimizing collection-induced changes, analyzing a copy of the evidence copy, and checksumming and cryptographically signing collected evidence where feasible (§§2–3). They also recommend testing procedures before a crisis. Confidence is not quantified. ^v1

## Summary

The document gives a practical precursor to an incident evidence ledger. It combines a time-referenced responder transcript, identification of tools and evidence, signed notes, preserved originals, documented transfers and methods another expert can test. This is more informative than an operator's retrospective narrative because a reviewer can ask exactly who performed an acquisition or alteration, when, on what media, and through which method.

Its assurances remain procedural and conditional. A signature authenticates a record from its signer; it cannot establish that unrecorded actions did not occur. The RFC does not prescribe a transparency service, independent timestamp authority, hardware collector or externally witnessed completeness protocol. Historical tool/algorithm examples should not be copied as current cryptographic recommendations.

## Key numbers

- No measured evidence-loss rate, inter-examiner agreement, incident sample or implementation cost.

## Methods and limits

Best-practice recommendations with explicit jurisdiction and feasibility qualifications (§1). Volatile collection changes state; a rootkit can distort observations even when collection tools are separately protected (§5). No real incident account is validated in the RFC.
