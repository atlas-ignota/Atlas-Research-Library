---
type: "source"
kind: "standard"
title: "The Entity Attestation Token (EAT)"
author: ["Lundblade, L.","Mandyam, G.","O'Donoghue, J.","Wallace, C."]
issued: "2025-04"
publisher: "RFC Editor"
link: "http://dx.doi.org/10.17487/RFC9711"
doi: "10.17487/rfc9711"
report-number: "RFC 9711"
bib: "verified"
accessed: "2026-10-13"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Entity Attestation Token (EAT)

**Provenance.** Official RFC abstract, status and framework contents read; DOI metadata verified with the named helper. Detailed encodings were not exhaustively reviewed.

**Who is behind it.** IETF Standards Track; authors list Security Theory LLC, Qualcomm Technologies and Red Hound Software affiliations.

## Facts

- The specification represents IETF consensus: "This is an Internet Standards Track document." (Status). As of April 2025; original status statement. ^f1
- EAT is "either a CBOR Web Token (CWT) or a JSON Web Token (JWT)" (Abstract), carrying attestation claims about an entity. Same date; original format specification. ^f2
- NVIDIA's [NRAS introduction](https://docs.nvidia.com/attestation/cloud-services/latest/nras/nras_introduction.html), updated 2026-10-06, advertises "Signed EAT Tokens" (Key Advantages). As of access 2026-10-13; original vendor deployment claim, not independently exercised here. ^f3

## Views

- The authors position EAT as input to a relying party's trust decision (Abstract); the claim format alone does not establish classifier completion. The latter is this reader's inference. ^v1
