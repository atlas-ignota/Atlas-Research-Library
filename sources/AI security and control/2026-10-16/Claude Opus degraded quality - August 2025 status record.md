---
type: source
kind: webpage
title: "Claude Opus 4.1 and Opus 4 degraded quality"
author: ["Anthropic"]
issued: 2025-08-29
publisher: "Anthropic Status"
link: "https://status.claude.com/incidents/h26lykctfnsz"
accessed: 2026-10-16
tier: 2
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

**Provenance.** Original status page and [Statuspage JSON](https://status.claude.com/api/v2/incidents/h26lykctfnsz.json), fetched and read; old status.anthropic.com address now redirects. Found through [[Claude degraded quality - Willison August 2025]].

**Who is behind it.** Developer-maintained incident record; timestamps measure communication/status operations unless the body explicitly dates exposure.

## Facts
- The identified update at August 29, 17:02:07 UTC dates Opus 4.1 exposure from August 25, 17:30 to August 28, 02:00 UTC (“degradation in quality”). Original status/body plus display_at metadata, as retrieved October 16, 2026. ^f1
- It reports Opus 4.1 already rolled back, with Opus 4.0 still in progress (“in the process”). Original acknowledgement, as of August 29. ^f2
- Resolution displays August 30, 02:12:26 UTC. Its current body links the later postmortem, but JSON updated_at dates that edit September 17, 20:42:43 UTC (“technical postmortem”). Original version metadata; do not date that link to August 30. ^f3

## Views
- Anthropic states its efficiency changes intended to preserve response quality; intent is a company claim, not an established absence of service incentives. ^v1

## Summary
Library interpretation: retrospective exposure windows, announcement windows and status-open duration measure different things. Later edits can attach a newer explanation to an older displayed timestamp.

## Key numbers
- Arithmetic: Opus 4.1 exposure 56 h 30 m; onset to acknowledgement 95 h 32 m; exposure end to acknowledgement 39 h 02 m; acknowledgement to status closure 9 h 10 m. Seconds omitted for readability.

## Methods and limits
Exposure is the operator’s retrospective estimate. No first-report or internal detection time. The broader September bugs are separately tracked; August closure does not establish all models recovered.
