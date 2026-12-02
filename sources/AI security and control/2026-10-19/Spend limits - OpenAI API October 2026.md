---
type: source
kind: webpage
title: "Spend limits"
author: ["OpenAI"]
publisher: "OpenAI API documentation"
link: "https://developers.openai.com/api/docs/guides/spend-limits"
accessed: 2026-10-19
tier: 1
areas: ["AI security and control"]
topics: ["Cloud budget controls and spending-stop latency"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Spend limits

**Provenance.** Official OpenAI documentation, current as accessed 2026-10-19. The documentation-index preamble aimed at automated readers was ignored and omitted.

**Who is behind it.** OpenAI specifies its own API behavior; no exhaustion experiment was run.

## Facts

- Hard limits apply at organization or project level; affected requests return "a 429 error" with distinct spend-limit codes (Understand hard-limit behavior). As of access; original documented control. ^f1
- The configuration explicitly requires enabling "Enforce a hard limit" (Configure a spend limit). As of access; original. Alerts alone continue traffic. ^f2
- "Enforcement is not instantaneous" because limit state propagates (Understand hard-limit behavior). As of access; original overshoot caveat, without a numeric bound. ^f3

## Views

- OpenAI recommends alerts before a hard limit to allow investigation or adjustment (Spend alerts). ^v1

## Summary

Both organization and project hard limits can bind a request. Raising/removing a reached limit restores traffic after propagation; otherwise it resets next monthly cycle. The provider-assigned monthly usage ceiling is a separate control. This current edition must not be replaced with historical advice that every project budget is merely advisory.

## Methods and limits

Tracked spending and propagation determine enforcement; the page offers no measured maximum overshoot or guarantee concerning already-running external work.
