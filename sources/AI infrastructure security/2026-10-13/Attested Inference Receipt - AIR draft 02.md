---
type: "source"
kind: "standard"
title: "Attested Inference Receipt (AIR): A COSE/CWT Profile for Confidential AI Inference"
author: ["Tsyrulnikov, Borys"]
issued: "2026-07-05"
publisher: "IETF Datatracker (individual Internet-Draft)"
report-number: "draft-tsyrulnikov-rats-attested-inference-receipt-02"
link: "https://datatracker.ietf.org/doc/html/draft-tsyrulnikov-rats-attested-inference-receipt-02"
tier: 2
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Attestation evidence, appraisal and admission policies","Remote attestation of AI inference"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Attested Inference Receipt (AIR)

**Provenance.** Revision 02: framing, claims, §§10–11 trust limits and §14 implementation status read. Individual draft; Datatracker explicitly says IETF has not endorsed it.

**Who is behind it.** Cyntrisec's Borys Tsyrulnikov proposes a profile implemented by his own company.

## Facts

- AIR carries model and request/response hashes with platform metadata: "Attester-signed Evidence, not an appraisal verdict" (Abstract). As of 2026-07-05; original draft. ^f1
- Separate system-prompt commitments are a "future profile" (§10.2). Same date; original scope limit. ^f2
- EphemeralML is classified "Demonstration" (§14.1); Nitro has the enforced provenance path, while TDX/GCP still split evidence. Same date; original self-report. ^f3

## Views

- Tsyrulnikov assumes an honest measured workload and external platform appraisal (§11.1); no quantified confidence. ^v1

## Summary

The profile makes portable signed receipts possible. It does not independently verify every signed claim: serialized artifact identity differs from executed arithmetic (§11.5), and boot evidence differs from event timing (§11.1). GPU evidence and multi-stage pipelines are outside v1. No dedicated classifier-completion field appears in the claims map. Adding a classifier field would therefore be only part of the work. The implementation must also prevent signing before checking, bind the checked content to the released output, and make missing checks visible. These are this reader's proposed acceptance criteria, not properties supplied by AIR.

## Key numbers

- Revision 02; no latency or dollar benchmark supplied.

## Methods and limits

Specification and builder's implementation account; no independent deployment audit or customer adoption demonstrated. External audit freshness/completeness require additional mechanisms (§11.4.1).
