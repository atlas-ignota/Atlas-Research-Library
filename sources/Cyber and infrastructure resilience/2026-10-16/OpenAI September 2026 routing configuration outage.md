---
type: source
kind: report
title: "Elevated errors across ChatGPT and Codex"
author: ["OpenAI"]
issued: 2026-09-03
publisher: "OpenAI Status"
link: "https://status.openai.com/incidents/01M1KWEDH417T2CF44YYHZDFCR/write-up"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Elevated errors across ChatGPT and Codex

**Provenance.** Original incident write-up read in valid fetch-source text; September 3 is the incident date, with no separate write-up publication date displayed. [Incident history](https://status.openai.com/incidents/01M1KWEDH417T2CF44YYHZDFCR) is another presentation of the same incident.

**Who is behind it.** OpenAI describes its own routing failure and remediation; no independent audit or customer denominator.

## Facts
- "Our routing system incorrectly interpreted a configuration update and stopped directing requests to available services." Returning traffic then overloaded recovering services (Root Cause). As of 2026-09-03; original provider account. ^f1
- Errors affected ChatGPT web/mobile/desktop, Codex CLI/desktop, and some login/account/site operations: "not found" responses were among symptoms (Impact). As of 2026-09-03; original. The general API Platform is not listed. ^f2

## Views
- OpenAI proposes retaining valid routes, limiting rollout reach, distributing returning traffic and fixing escalation gaps (Prevention). Implemented versus identified improvements are not individually distinguished. ^v1

## Summary
An internal routing change made healthy services unreachable, then recovery demand prolonged disruption. The account provides a specific cause but does not determine the causes of simultaneous Anthropic/xAI incidents.

## Key numbers
- Approximately 07:43–08:20 PDT, or 14:43–15:20 UTC, September 3 (Summary; Resolution): about 37 minutes for broad disruption.

## Methods and limits
Provider chronology only; no request loss, geographic partition or customer failover measurements. An overlapping interval is neither proof of common cause nor complete causal independence.
