---
type: "source"
kind: "post"
title: "Claude 3.5 Sonnet routing?"
author: ["Aman (amanrs)", "Cursor community contributors"]
issued: "2024-10-29"
publisher: "Cursor Community Forum"
link: "https://forum.cursor.com/t/claude-3-5-sonnet-routing/25305"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Claude 3.5 Sonnet routing?

## Provenance

Read the original October 29–30 discussion, especially Aman's October 30 post 9. Found through Anthropic downstream/fallback searches. Thread author is m955; operational explanation is attributed specifically to Aman (amanrs), rather than to every participant.

## Who is behind it

Aman writes in the first person about Cursor's routing; the delegated reader identified an admin account. This session did not independently authenticate identity/employment. Other posts are customer anecdotes, not controlled model-performance comparisons.

## Facts

- Aman reports that Anthropic downtime triggered substitution to GPT-4o and calls the October 29 disruption momentary, with no numeric switch delay. Exact anchor: "We switch to GPT-4o only when anthropic has downtime" (Post 9, October 30, 04:10). As of 2024-10-30. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- The replacement reused Sonnet prompts, which Aman says caused incorrect GPT-3.5 self-identification; an error notification was not shown during that brief outage. Exact anchor: "re-uses our sonnet prompts" (Post 9). As of 2024-10-30. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

## Views

- Aman promises clearer notification next time and attributes some user suspicion to unreported upstream downtime (post 9). Users Ethras and Denis favor visible model changes; their trust/quality concerns are attributed preferences, not verified output-regression measurements. ^v1

## Summary

This thread documents actual cross-model substitution during upstream trouble, rather than a generic capability description. It also reveals that preserving responses can create a different failure: unchanged prompts may confuse a substitute model, while an unchanged interface can leave users unaware of which model answered.

The case supports technical feasibility of continuing a coding chat on another model family. It does not quantify task success, latency, switching frequency or economic cost. Customer reports that direct Anthropic access solved a task better are uncontrolled and cannot establish a measured reliability difference. During a universal model recall, comparable substitution would need validation of task quality and user expectations in addition to HTTP availability.

## Key numbers

- No numerical outage duration, affected-user count or switch latency appears in the operational explanation.

## Methods and limits

- Forum operator claim, without request traces; no linkage to a uniquely identified Anthropic incident.
- A model's self-identification is not independently reliable evidence of the underlying model.
