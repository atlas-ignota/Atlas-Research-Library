---
type: source
kind: standard
title: "An Architecture for Trustworthy and Transparent Digital Supply Chains"
author: ["Birkholz, H.", "Delignat-Lavaud, A.", "Fournet, C.", "Deshpande, Y.", "Lasker, S."]
issued: 2026-06
publisher: "RFC Editor"
link: "http://dx.doi.org/10.17487/RFC9943"
doi: "10.17487/rfc9943"
report-number: "RFC 9943"
accessed: 2026-10-15
license: "IETF Trust Legal Provisions; BCP 78"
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

# An Architecture for Trustworthy and Transparent Digital Supply Chains

**Provenance.** Final RFC 9943, fetched from RFC Editor. Delegated reader examined architecture, registration/auditing policy, statements, receipts, privacy and security sections; parent wrote this note. DOI helper verified bibliography. Earlier architecture drafts are versions of this work, not separate evidence.

**Who is behind it.** IETF Standards Track consensus architecture; authors at Fraunhofer SIT, Microsoft and ARM. It defines interoperable assurances rather than evaluating any particular transparency-service vendor or incident review.

## Facts

- Signed statements receive independently checkable evidence of registration: "Receipts demonstrate inclusion" (§4). As of June 2026 final RFC; original specified mechanism, not a field measurement. ^f1
- Registration does not establish truth: "registering a Statement only proves it was produced by an Issuer." (§9.2). Same version; original explicit assurance boundary. ^f2
- Completeness of submission is not assured: issuers can "selectively submit some but not all" statements (§9.3). Same version; original explicit limitation. ^f3
- Receipt profiles "MUST support inclusion proofs"; consistency proof support is optional (§3, definition of Receipt). The underlying verifiable data structure must nevertheless provide append-only operation, non-equivocation and replayability (§5.1.3). Same version; original requirements. A particular receipt alone is not proof those whole-service properties were continuously met. ^f4
- Uses extend to "deployment records", patch logs, vulnerability scans and audit reports (§§2, 6). Same version; examples in the specification, not evidence of operational incident-review deployments. ^f5

## Views

- The architecture's authors advocate shared, auditable statements from multiple issuers and transparency services, with registered policies/trust anchors and enough collateral to replay registration checks (§§4–5). This reduces dependence on one issuer's private database; no quantitative confidence or incident success rate is provided. ^v1

## Summary

SCITT supplies a general format for attributing statements and proving their registration. An incident operator, external responder and affected service could each sign statements about the same identified deployment or evidence artifact. A transparency service checks signature and admission policy, commits the statement and returns a receipt. Underlying evidence can remain in adjacent storage, referenced cryptographically; an authorized auditor still needs that evidence and verification collateral.

Registration order need not equal issue order (§9.1). An authentic issuer can make a false claim (§9.2). Even an honest log cannot expose records the issuer never submits (§9.3). A response account therefore needs a separate capture-coverage agreement and independent observations of the claimed effects.

The key-compromise recovery provisions also matter: §9.4.2 allows recovery from a pre-compromise sequence and new receipts. An incident protocol should preserve old externally held receipts and explain any recovery, rather than treating a newly valid view as a complete history.

## Key numbers

- No incident sample, end-to-end deployment benchmark, capture-recall measurement or staffing estimate.

## Methods and limits

Architecture and cryptographic roles, not a tested response workflow. Statement storage/management and discovery/notification are outside scope (§1). Check non-equivocation and witness arrangements in the actual service; generic SCITT conformance is not a completeness certificate.
