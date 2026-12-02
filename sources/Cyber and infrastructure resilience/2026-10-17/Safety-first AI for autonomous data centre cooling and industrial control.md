---
type: "source"
kind: "post"
title: "Safety-first AI for autonomous data centre cooling and industrial control"
author: ["Gamble, Chris","Gao, Jim"]
issued: "2018-08-17"
publisher: "Google DeepMind"
link: "https://deepmind.google/blog/safety-first-ai-for-autonomous-data-centre-cooling-and-industrial-control/"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Direct AI cooling control at Google

**Provenance.** Entire article read from the official fetched page, found via deployment searches. The older discover/blog URL is a version of this work.

**Who is behind it.** DeepMind/Google developers describing their own infrastructure and benefits; no independent audit or facility-level data.

## Facts
- The system is "directly controlling data centre cooling" in multiple facilities (opening), replacing 2016 operator-implemented advice. Original deployment report as of 2018-08-17. ^f1
- Decisions occur "Every five minutes" from sensor snapshots (How it works). Cloud-selected actions pass local verification before implementation. Same date; original architecture. ^f2
- Operator-defined constraints and local checks provide "two-layer verification"; staff can "exit AI control mode at any time" (Designed for safety and reliability). Same date; fallback uses on-site rules and heuristics. ^f3
- Operator Dan Fuenffinger describes unexpectedly producing "colder than normal water" in winter (closing discussion). Same date; beneficial surprise, not a reported incident. ^f4
- The safety infographic states "Automatic failover" to a neutral state after constraint violations and "Smooth transfer" to prevent abrupt changes; it also depicts continuous monitoring, cloud/infrastructure communication, uncertainty filtering, dual verification, rule-based backup and superseding human override (visually checked). Same date; original design claims, not an adversarial test. ^f5

## Views
- Authors expect improving performance and broader industrial use while deliberately narrowing the optimization regime for safety; confidence is qualitative. ^v1

## Summary
This source establishes deployed supervisory control, with uncertainty filtering and local constraints. It reports roughly 30% average cooling-efficiency improvement, measured in kW/ton against historical performance, rather than whole-site energy savings.

## Key numbers
- Five-minute control interval; approximately 30% improvement (How it works; Increasing energy savings).

## Methods and limits
No raw evaluation data, numerical safety limits, security test or incident denominator. The eight-mechanism infographic was visually checked against its HTML alt text; it supplies design assertions rather than measured failover performance.
