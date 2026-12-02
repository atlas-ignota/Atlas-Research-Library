---
type: "source"
kind: "webpage"
title: "Security for mission-critical infrastructure"
author: ["Phaidra"]
publisher: "Phaidra"
link: "https://www.phaidra.ai/security"
tier: 3
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Phaidra product and connectivity boundaries

**Provenance.** Entire current security page read. Undated; access date does not establish when these controls began.

**Who is behind it.** Vendor security assertions; detailed audit reports are offered under NDA and were not read.

## Facts
- Prism is "read-only by design" and has no control-system writes (Two products). As of access 2026-10-17; original product claim. ^f1
- The Liquid Cooling Agent can act, with a "defined set of permissions" (Constrained autonomy). Same vintage; claim, not a disclosed per-site permission table. ^f2
- Connectivity uses "A single outbound TLS connection" and "No persistent remote access" (Customer-controlled connectivity). Same vintage; network-initiation statements, which do not establish that a control agent cannot return commands over an established session. ^f3

## Views
- Phaidra argues narrow agents reduce blast radius. No adversarial measurement is provided. ^v1
