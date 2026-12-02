---
type: source
kind: webpage
title: "GPU Claims — Advanced Documentation"
author: ["NVIDIA"]
publisher: "NVIDIA"
link: "https://docs.nvidia.com/attestation/advanced-documentation/latest/claims-guide/gpu_claims.html"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GPU Claims — Advanced Documentation

## Provenance
Read NVIDIA's live claims tables, especially versions 3.0 and 4.0, following attestation documentation searches. Undated mutable page; retrieved with fetch-source.

## Who is behind it
NVIDIA specifies its own verifier's supported claims. Authoritative on intended schema, without independent assurance of evidence collection or verifier correctness.

## Facts
- The v3 overall boolean describes whether the "overall attestation result is successful or failed"; detached claims include report signatures, nonce, certificate/revocation checks and driver/vBIOS reference measurements (Overall/Detached Claims). Original vendor schema, accessed 2026-10-15. ^f1
- The nonce claim compares against the "initial input to the GPU" (v3 Detached Claims, ID18). Same access date; original schema. ^f2
- V4 adds checks for opaque values such as minimum security versions; older schemas fail with "EVIDENCE_REQUIRES_NEWER_CLAIMS_VERSION" when needed (Version4.0). Same date; original declared behavior. ^f3

## Views
Library inference: a successful hardware/firmware attestation must be composed with measured guest software, session binding and external enforcement. These tables do not define a model-output, erased-memory or stopped-workload certificate. ^v1
