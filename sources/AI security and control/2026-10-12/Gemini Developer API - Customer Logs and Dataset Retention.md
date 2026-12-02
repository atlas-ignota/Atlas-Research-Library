---
type: source
kind: webpage
title: "Data logging and sharing"
author: ["Google"]
issued: 2026-09-04
publisher: "Google AI for Developers"
link: "https://ai.google.dev/gemini-api/docs/logs-policy"
accessed: 2026-10-12
license: "CC BY 4.0; code samples Apache 2.0"
tier: 3
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Data logging and sharing

**Provenance.** Complete official page read 2026-10-12; displayed September 4 update. Separate from [[Gemini Developer API - Abuse Monitoring Retention]].

**Who is behind it.** Google describes developer-controlled logs and optional training contributions; vendor disclosure, no capture test.

## Facts

- For billing-enabled projects, customer logs are an opt-in and "separate from any logs held solely for abuse monitoring purposes" (opening; Data that can be shared). As of update; original. ^f1
- Default maximum is 55 days before marking deletion; configurable 7/14/28/55-day windows (How we use your data: "automatically marked for deletion"). Same date; original. ^f2
- Dataset logs can persist beyond normal expiry: "don't have set retention periods" (same section). Same date; original. ^f3

## Views

- Google offers datasets for downstream use and optional product/model improvement; sharing triggers different data-use terms. No confidence stated. ^v1
