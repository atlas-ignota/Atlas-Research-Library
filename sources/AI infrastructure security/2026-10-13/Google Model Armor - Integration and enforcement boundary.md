---
type: "source"
kind: "webpage"
title: "Model Armor overview"
author: ["Google Cloud"]
issued: "2026-10-12"
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/model-armor/overview"
license: "CC BY 4.0; code samples Apache 2.0"
accessed: "2026-10-13"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Model Armor overview

**Provenance.** Current official documentation, found by searching infrastructure-level filtering for customer models.

**Who is behind it.** Google's product specification and vendor claims; no independent efficacy estimate in the sections read.

## Facts

- The product supports deployments on Google Cloud and "other cloud providers" (opening). As of 2026-10-13; original scope description. ^f1
- In inspect-and-block mode, the "Policy Enforcement Point (PEP)" must implement blocking (Define the enforcement type, table). Same as-of date; original integration requirement. ^f2
- The service "doesn't track conversation history" and does not inspect encoded payloads (Limitations). Same as-of date; original limitations. ^f3

## Views

- Google recommends starting with inspection, tuning thresholds, then enabling blocking; it describes false-positive tradeoffs (Define the enforcement type; Confidence levels). Confidence is qualitative. ^v1
