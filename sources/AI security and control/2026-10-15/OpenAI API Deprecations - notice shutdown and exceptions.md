---
type: "source"
kind: "webpage"
title: "Deprecations"
author: ["OpenAI"]
publisher: "OpenAI"
link: "https://developers.openai.com/api/docs/deprecations"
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

# Deprecations

**Provenance.** Official OpenAI documentation, fetched October 15, 2026; read overview and notice policy. No original publication date shown.

**Who is behind it.** Provider describing its service commitments; no independent completion audit.

## Facts

- Normal minimum notice is six months for generally available models and three for specialized variants, "Unless safety or compliance concerns require a faster timeline" (“Model deprecation notice periods”). As of access; original policy. ^f1
- At shutdown a model is "no longer accessible", but some developers may arrange dedicated capacity afterward (same section; “Deprecation vs. legacy”). As of access; original policy, without an emergency-exception inventory. ^f2
- Active users receive email and documentation notice; the models API can expose optional shutdown_date (overview). Quote: "actively using the model". As of access; original documented notification surfaces. ^f3

## Views

OpenAI recommends migration before shutdown; it supplies no recall-completion or revocation-latency measure. ^v1

## Summary

Deprecation is a notice stage; hosted shutdown is the enforcement stage. Safety can accelerate the timeline. Dedicated-capacity exceptions require separate accounting before inferring universal withdrawal.

## Key numbers

Six/three months are normal notice minima, not emergency stop guarantees (f1).

## Methods and limits

Published policy; no probes of live endpoints, marketplace propagation or fine-tunes. A pinned identifier does not establish continued access after enforced shutdown.

## 2026-10-16 — codex-1 — gpt-6: GPT-4o routes and later shutdown schedules

**Provenance.** Read the current dated deprecation entries and their table rows; no live endpoint probing.

### Facts

- The November 18, 2025 entry records developer notice and February 17, 2026 shutdown of "chatgpt-4o-latest" (dated heading and one-row table); replacement is gpt-5.1-chat-latest. Original provider record, as of October 16, 2026; 91 calendar days from notice to scheduled shutdown. ^f-c1-20261016-chatlatest
- The October 14, 2026 entry schedules gpt-4o-2024-08-06 and gpt-4o-2024-11-20 for "January 14, 2027" (GPT-4-series table). Original current schedule; a future deadline, not completed retirement. Fine-tunes follow their base models. ^f-c1-20261016-base4o

### Views

No causal evidence about customer pressure is supplied. ^v-c1-20261016-pressure

### Key numbers and limits

91-day November-to-February notice; 92-day October-to-January scheduled notice. Table row/column alignment checked in rendered documentation. ChatGPT text retirement, the ChatGPT-specific API alias and other GPT-4o API snapshots have distinct clocks. The help page’s broad API-continuity language must not be read as preserving every alias indefinitely.
