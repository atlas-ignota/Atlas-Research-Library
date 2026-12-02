---
type: "source"
kind: "report"
title: "Google Gemini Rate Limiting"
author: ["Vapi"]
issued: "2026-01-21"
publisher: "Vapi Status"
link: "https://status.vapi.ai/incident/809181"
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

# Google Gemini Rate Limiting

## Provenance

Read every update in the original January 21–February 3 status record. Found through Google/Gemini downstream search. Treat it as recurrent/intermittent degradation, not thirteen days of complete service loss.

## Who is behind it

Vapi is the affected voice-agent platform. It reports communications with Google and later suspects regional Vertex exhaustion rather than organization-level quota. Google's underlying account and raw call statistics are not supplied.

## Facts

- The January 21 workaround notice lists six affected functions: Gemini LLM responses, transcription, voicemail detection, query tool, structured outputs and speech-to-speech. Replacing the query tool with a custom knowledge base or function tool is described as demanding. Exact anchor: "both high effort" (January 21, 20:11 UTC, Query tool). As of 2026-01-21. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- Fallbacks were reported deployed on January 22 at 07:30 UTC, 11h50 after the incident opened; renewed failure at 18:47 affected both primary and backup Gemini clients. Exact anchor: "impacting both our default and fallback Gemini clients" (January 22, 07:30 and 18:47 UTC). As of 2026-01-22. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

- Final closure on February 3 provides a mitigation specifically for gemini-2.5-flash while Google capacity problems were still being resolved. Exact anchor: "for gemini-2.5-flash" (February 3, 21:16 UTC). As of 2026-02-03. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f3

## Views

- Vapi recommends alternatives by function, including GPT-4.1, Deepgram, OpenAI/Anthropic structured outputs, and different voicemail providers. These are available workarounds, not measured adoption or equivalent quality. ^v1

- Vapi says the remaining issue is likely regional Vertex resource exhaustion rather than its own quota (January 27, 17:47). This is an explicitly uncertain diagnosis, not a confirmed Google root-cause report. ^v2

## Summary

Gemini dependence extended well beyond the visible model picker. One supplier supported speech recognition, retrieval/querying, voicemail decisions and structured post-processing in addition to conversational inference. Some workarounds were model changes, whereas replacing the query tool required application work. Query-tool fallback was still being implemented on January 26.

The operator did deploy fallback, but the default and backup Gemini clients were subsequently affected together. Their different client identities therefore did not demonstrate different failure domains. The final mitigation was restricted to one model. This is useful evidence of uneven recovery and integration costs, while its long open incident is not a continuous outage measurement. No user switching rate or successful-call count is disclosed.

## Key numbers

- Six named function categories, January 21 20:11 update (f1).
- 11h50 from opening to reported fallback deployment; another 11h17 to renewed default/fallback impairment, calculated from updates (f2).
- January 21 19:40 to February 3 21:16 is a 13d1h36 status-record interval, not continuous unavailability.

## Methods and limits

- No call/customer denominator, measured time per rerouted request or fallback quality result.
- Different provider clients can still share regional capacity and model dependencies; the exact alternate-client hosting architecture is not disclosed.
