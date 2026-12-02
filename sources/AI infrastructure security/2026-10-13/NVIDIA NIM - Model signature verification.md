---
type: "source"
kind: "webpage"
title: "Model Signature Verification"
author: ["NVIDIA"]
issued: "2026-10-06"
publisher: "NVIDIA NIM for LLM and VLM documentation"
link: "https://docs.nvidia.com/nim/large-language-models/latest/reference/model-signature-verification.html"
accessed: "2026-10-13"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity", "Adoption of outside AI-security controls"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Model Signature Verification

**Provenance.** Official workflow and October 6 update date read, including checksum/signature distinction and detached verification steps. Found through model-signing adoption research.

**Who is behind it.** NVIDIA documents its own catalog and serving product; coverage is a vendor statement, not an independently audited inventory.

## Facts

- NVIDIA says it "signs all models published to the NGC Catalog" using OpenSSF Model Signing (opening). As of 2026-10-06; original operator claim. ^f1
- "NIM automatically performs internal checksum verification of downloaded files." (Note). Same date; original behavior specification. External cryptographic verification is described separately. ^f2
- Verification uses the detached "result.sigstore" bundle, NVIDIA public certificate and downloaded model directory (Download Signature / Verify Signature). Same date; original supported workflow. ^f3

## Views

- NVIDIA recommends independent verification for customers requiring artifact authenticity (opening). No customer enforcement count or separate signing charge is reported. ^v1
