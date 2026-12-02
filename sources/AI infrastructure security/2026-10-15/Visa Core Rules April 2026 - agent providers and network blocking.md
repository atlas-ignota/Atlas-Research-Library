---
type: source
kind: standard
title: "Visa Core Rules and Visa Product and Service Rules (18 April 2026)"
author: ["Visa"]
publisher: "Visa"
link: "https://africa.visa.com/content/dam/VCOM/download/about-visa/visa-rules-public.pdf"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent identity, delegation and accountable gateways"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
issued: 2026-04-18
status: unreviewed
standing: noncanonical
---

# Visa Core Rules: agent providers and network blocking

**Provenance.** Official public PDF; selected §§1.9.1.3–4 and 4.1.24 read from `fetch-source` text after a Visa reading agent located them. Printed pages below. No library full text: opening notice says "The Visa Rules must not be duplicated" without permission.

**Who is behind it.** Visa's participation rules. The opening notice says proprietary/competitive and some security details are omitted.

## Facts
- Enablers must register/enroll, use Visa tokens for stored credentials and comply with PCI DSS. Provider contracts must allow them to "immediately terminate" for cause, fraud/other activity or Visa request (§4.1.24.1, p.254). Original rules, edition 2026-04-18. ^f1
- Providers register directly or through enablers; pre-transaction requirements include cardholder consent and identity verification (§§4.1.24.2–3, pp.255–256). Anchor: "register with Visa". Original rules, edition 2026-04-18. ^f2
- Visa can disqualify providers at its "sole discretion" (§4.1.24.11, p.260) and permanently prohibit enablers/providers (§1.9.1.4, p.133). Original rules, edition 2026-04-18. ^f3
- Visa may block or require blocking identifiers/system functions, including authorizations, clearing and token provisioning, "without prior notice" (§1.9.1.3, pp.132–133). Original rules, edition 2026-04-18. ^f4

## Views
- Lane assessment: these are stronger intervention rights than launch-page claims; no technical cascade, execution deadline or agent-company KYB checklist is disclosed in these sections. ^v1

## Summary
Registration, provider termination and network blocking operate at different boundaries. They do not establish a measured complete-stop guarantee.

## Key numbers
- Edition: 2026-04-18. No revocation-latency figure in sections read.

## Methods and limits
Selected public provisions only; operational VIC specifications remain separate.
