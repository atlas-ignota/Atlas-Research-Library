---
type: source
kind: webpage
title: "AICert: Making AI Traceable and Transparent"
author: ["Mithril Security"]
publisher: "Mithril Security"
link: "https://aicert.mithrilsecurity.io/en/latest/"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AICert: Making AI Traceable and Transparent

**Provenance.** Official overview and limitations read after following training-provenance references. No publication date is displayed.

**Who is behind it.** Confidential-computing vendor describing its product; claims of irrefutability and zero slowdown require independent validation.

## Facts
- The overview says "AICert is still under development" (Use cases warning). As of access 2026-10-13; original project status. ^f1
- Its attestation uses "Trusted Platform Modules (TPMs)" (What is AICert?). Same as-of; original architecture description. ^f2

## Views
- Mithril proposes certificates binding final weights to training code, data and measured software. Its explicit limit is "AICert does not audit the code or input data for threats" (Limitations). ^v1

## Summary
AICert's endpoint is verifiable training lineage through measured boot and a hardware trust root. A consumer checks which procedure produced an artifact, then separately assesses that procedure. The documentation also requires inspection of AICert's own stack. It does not establish that authentic code or data are safe.

## Key numbers
- No measured attack-resistance rate is supplied in the overview.

## Methods and limits
Architecture documentation, not a state-level penetration test. GPU support is listed as forthcoming.
