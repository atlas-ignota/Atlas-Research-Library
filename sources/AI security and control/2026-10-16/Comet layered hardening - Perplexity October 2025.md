---
type: "source"
kind: "post"
title: "Mitigating prompt injection in Comet"
author: ["Perplexity Security Team"]
issued: "2025-10-22"
publisher: "Perplexity"
link: "https://www.perplexity.ai/hub/blog/mitigating-prompt-injection-in-comet"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Mitigating prompt injection in Comet

**Provenance.** Complete original article extracted from embedded blog data after browser fetch failure. Citation also names Kyle Polley, Cam Sackett, Phi Hoang, Beejoli Shah and Jesse Dwyer. Embedded model-directed reinforcement example omitted.

**Who is behind it.** Product security team describing its own deployment; leadership and low-latency claims lack comparative measurements.

## Facts

- Vendor says “our security system runs classifier checks before the assistant takes action” (Layer 1). As of October 22, 2025; original deployment claim. ^f1
- Sensitive operations trigger confirmation: “Comet pauses for your confirmation” (Layer 3), including messages, calendar changes and final purchases. Same date; vendor account, not independent testing. ^f2

## Views

- Perplexity argues overlapping classification, structured boundaries, confirmations and notifications raise attack costs; no stated numerical confidence (Our defense-in-depth design). ^v1

## Summary

The post describes four layers and continuous updates from bounty reports and red teams. It claims detection covers hidden HTML and image instructions. It does not name Brave or map any layer to a particular disclosed vulnerability or patch.

## Key numbers

Four described layers; no ASR or measured false-positive rate.

## Methods and limits

No model version, attack budget, operating cost, deployment denominator, incident repair duration or reproducible evaluation.
