---
type: source
kind: post
title: "Claude Opus 4.1 and Opus 4 degraded quality"
author: ["Willison, Simon"]
issued: 2025-08-30
publisher: "Simon Willison’s Weblog"
link: "https://simonwillison.net/2025/Aug/30/claude-degraded-quality/"
accessed: 2026-10-16
tier: 3
areas: ["AI security and control"]
topics: ["Serving configuration integrity and behavior incidents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Claude Opus 4.1 and Opus 4 degraded quality

**Provenance.** Entire contemporary link post read, including its direct original-status link.

**Who is behind it.** Outside developer commentary interpreting the operator’s status record; no independent telemetry is presented.

## Facts
- Willison describes “genuine model degradation for 56.5 hours” (opening) and quotes Anthropic’s Opus exposure interval. Repeats [original status](https://status.claude.com/incidents/h26lykctfnsz), independently read here; as of August 30, 2025. ^f1

## Views
- He stresses the distinction between unchanged model weights and degraded inference behavior. The evidence supports a serving-stack incident, not a public measure of all degraded Claude requests. ^v1
