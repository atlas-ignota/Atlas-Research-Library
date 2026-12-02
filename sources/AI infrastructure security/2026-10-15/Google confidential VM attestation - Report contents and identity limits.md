---
type: "source"
kind: "webpage"
title: "Google Cloud Attestation token claims"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/confidential-computing/confidential-vm/docs/token-claims"
accessed: "2026-10-15"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Google Cloud Attestation token claims

**Provenance.** Official reference; AMD SEV/TDX token examples, high-level claims, TDX measurements and submodule claims read.

**Who is behind it.** Google defines claims issued by its attestation service; this is a schema, not an audit of token issuance.

## Facts
- Tokens identify hardware with "hwmodel" and carry zone/project/instance claims (examples; Submods). As of 2026-10-15; original schema. ^f1
- TDX includes initial-domain measurement "mrtd" and runtime registers rtmr0–3; rtmr3 covers customer runtime extensions/applications (Intel TDX claims). Same date; original field description, not a promise every application extends a complete history. ^f2
- Google warns "Don't use these measurements in access policies" for footnoted infrastructure-dependent measurements that can change after firmware updates (TDX footnote). Same date; original caution. ^f3

## Views
- Library inference: receiving or retaining attestation reveals claimed platform/measurement identity, not arbitrary runtime plaintext or model intent. Provider receipt is established separately by the attestation protocol. ^v1
