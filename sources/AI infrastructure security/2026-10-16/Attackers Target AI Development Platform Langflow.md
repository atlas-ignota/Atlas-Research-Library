---
type: "source"
kind: "report"
title: "Attackers Target AI Development Platform Langflow"
author: ["Metcalfe-Pearce, Adam"]
issued: "2026-10-06"
publisher: "F5 Labs"
link: "https://www.f5.com/labs/articles/attackers-target-ai-development-platform-langflow"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.f5.com/labs/articles/attackers-target-ai-development-platform-langflow"
---

# Attackers Target AI Development Platform Langflow

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://www.f5.com/labs/articles/attackers-target-ai-development-platform-langflow). Scope: Original HTML: title/byline/date; Introduction; complete Langflow section including vulnerability context, observed behavior and threat assessment; Conclusion; Recommendations; Authors & Contributors. Wider CVE time series not used.

## Who is behind it

F5 Labs researcher Adam Metcalfe-Pearce analyzes the vendor’s honeynet telemetry; the article also markets F5 WAF products.

## Facts

- F5 reports 405 Langflow-related honeynet events from 55 source IPs during September 2026, including exploitation attempts and "benign controls" (Langflow section, opening paragraphs). Original vendor telemetry; these are not confirmed production compromises. ^f1
- Behavioral tags overlap: 405 code-injection, 329 command-execution and 310 information-leakage matches include the "same requests matching several rules" (Langflow section, third paragraph). Original September 2026 telemetry; counts must not be added. ^f2

## Views

- F5 recommends prioritizing exposed Langflow remediation (Recommendations); payload and exposure evidence do not measure attack success. ^v1

## Summary

The honeynet records attempted exploitation. Request counts and overlapping tags establish neither operator counts nor successful production compromises.

## Key numbers

405 events / 55 IPs; overlapping tags 405/329/310 (Langflow section).

## Methods and limits

Vendor observation; no independent telemetry or patch reproduction. Two Langflow facts checked; other CVE series omitted.
