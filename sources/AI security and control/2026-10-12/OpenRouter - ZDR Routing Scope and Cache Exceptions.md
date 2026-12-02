---
type: source
kind: webpage
title: "Zero Data Retention"
author: ["OpenRouter"]
publisher: "OpenRouter documentation"
link: "https://openrouter.ai/docs/guides/features/zdr"
accessed: 2026-10-12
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

# Zero Data Retention

**Provenance.** Read routing scope, caching and private-deployment declarations on 2026-10-12. Documentation-index text aimed at automated readers was omitted.

**Who is behind it.** Router classifies upstream policies; private-deployment declarations are customer attestations.

## Facts

- ZDR enforcement "only applies to provider routing for inference requests", with separate tool/plugin terms (opening). As of access; original platform policy. ^f1
- Router treats in-memory prompt caches as compatible with ZDR: "not considered “retaining” data" (Caching). Same date; original policy definition. ^f2
- Private-deployment declarations are "not independent verification by OpenRouter" of upstream contractual behavior (Overrides and attestations). Same date; original disclosure. ^f3

## Views

- OpenRouter takes a conservative retaining/training classification when upstream policy is unclear (How OpenRouter Manages Data Policies); stated policy, not measured adherence. ^v1
