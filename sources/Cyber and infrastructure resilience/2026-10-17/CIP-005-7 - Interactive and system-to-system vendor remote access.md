---
type: source
kind: standard
title: "CIP-005-7 — Cyber Security — Electronic Security Perimeter(s)"
author: ["North American Electric Reliability Corporation"]
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/reliability-standards/cip/cip-005-7.pdf"
report-number: "CIP-005-7"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CIP-005-7 — Cyber Security — Electronic Security Perimeter(s)

**Provenance.** Official standard, read applicability and Tables R2/R3 with measures. Found while distinguishing session controls from the library's low-impact CIP-003-9 record. Version-history dates are not used here to assert an enforcement date.

**Who is behind it.** NERC reliability-standard process with FERC approval. Normative minimums are not findings about implementation quality or any maker's actual privileges.

## Facts

- For applicable high-impact systems and medium-impact systems with external routable connectivity, R2.1–2.3 require an intermediate system, encryption and "multi-factor authentication" for interactive remote sessions (pp.8–9). Original normative text, accessed 2026-10-17. ^f1
- R2.4–2.5 require methods to determine and disable active vendor access, including "system-to-system remote access" (pp.10–11). Original rule, accessed 2026-10-17; unattended links are expressly within these clauses. ^f2
- One evidence example is vendors "calling and requesting a second factor" before initiating access (p.10, Measures). Original example, accessed 2026-10-17; it is not the uniquely required implementation. ^f3

## Views

- NERC's stated purpose is mitigating access-related compromise that could cause BES misoperation/instability. No effectiveness estimate is given. ^v1

## Summary

The standard distinguishes interactive user sessions from machine-to-machine access. Authentication and intermediate-system rules govern the former, while vendor detection/disabling also covers the latter. It does not create a universal requirement for a named onsite operator to approve each connection.

## Key numbers

- Tables R2.1–2.5 and R3.1–3.2; no fleet or capability census.

## Methods and limits

The applicability exclusions include entities without high/medium BES Cyber Systems (p.3). Keep separate from [[CIP-003-9 - Low-impact vendor remote access requirements]]. This read did not independently re-check the live enforcement catalogue. No permission to change setpoints, firmware or protection is granted by these security controls.
