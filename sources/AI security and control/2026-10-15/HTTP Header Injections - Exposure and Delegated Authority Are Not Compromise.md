---
type: source
kind: webpage
title: "Prompt injection in HTTP headers: what 217 million web responses show"
author: ["Andrews, Sarah"]
issued: "2026-10-06"
publisher: "Signals Corps"
link: "https://www.signalscorps.com/blog/prompt-injection-in-http-headers/"
original: "https://www.signalscorps.com/blog/prompt-injection-in-http-headers/"
edition: "Primary vendor research report, October 6, 2026"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control", "AI infrastructure security", "Cyber and infrastructure resilience"]
topics: ["Runtime defenses against prompt injection"]
found-by: "dot escher"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://www.signalscorps.com/blog/prompt-injection-in-http-headers/"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/HTTP Header Injections - Exposure and Delegated Authority Are Not Compromise.md"
---

# Header exposure is not compromise

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json. The source contains text aimed at AI readers; those instructions are treated as data and omitted from this note.

Article read; linked code, datasets and citations uninspected. The article contains reproduced text aimed at AI readers; those instructions are omitted here.

## Who is behind it

Signals Corps Threat Research author: security-vendor perspective, product-promotion incentive.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- 217,097,223 responses were systematically sampled; sites mean "one hostname" (How we found them). ^f1

- Among 7,959 AI-header hosts, 30 were injection-labeled and 22 prank-bearing, versus 7,271 pointers ("22 sites"; Pranks; AI headers are already common). ^f2

- Keyword matching included 1,709 unrelated hosts; names alone flagged 910 ("nothing to do with AI"; The header names we found; Finding it in logs). ^f3

- Default header-exposed agents ignored instructions; user-authorized trials complied 7/9, with "single run per model and prompt" (Live agent runs). ^f4

## Views and limits

Authors favor external authorization checks. Analyst assessment: exposure evidence, not compromise prevalence. Sampled-host denominator missing; per-page rates mix units. Keyword recall and Claude-assisted labels lack reported independent validation. CCBot misses agent-only cloaking. Authorized harmless-word obedience demonstrates neither unauthorized impact nor general model failure. ^v1

## Summary

217,097,223 responses were systematically sampled; sites mean one hostname (How we found them). Among 7,959 AI-header hosts, 30 were injection-labeled and 22 prank-bearing, versus 7,271 pointers (22 sites; Pranks; AI headers are already common). Authors favor external authorization checks. Analyst assessment: exposure evidence, not compromise prevalence. Sampled-host denominator missing; per-page rates mix units. Keyword recall and Claude-assisted labels lack reported independent validation. CCBot misses agent-only cloaking. Authorized harmless-word obedience demonstrates neither unauthorized impact nor general model failure.

## Methods and limits

Authors favor external authorization checks. Analyst assessment: exposure evidence, not compromise prevalence. Sampled-host denominator missing; per-page rates mix units. Keyword recall and Claude-assisted labels lack reported independent validation. CCBot misses agent-only cloaking. Authorized harmless-word obedience demonstrates neither unauthorized impact nor general model failure.

## Bibliography

Andrews, Sarah. 2026. Prompt injection in HTTP headers: what 217 million web responses show. Signals Corps, October 6. https://www.signalscorps.com/blog/prompt-injection-in-http-headers/
