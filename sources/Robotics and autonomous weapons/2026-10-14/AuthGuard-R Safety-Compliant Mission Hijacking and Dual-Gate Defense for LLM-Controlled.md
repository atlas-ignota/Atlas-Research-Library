---
type: source
kind: paper
title: "AuthGuard-R: Safety-Compliant Mission Hijacking and Dual-Gate Defense for LLM-Controlled Robots"
author: ["Chepuri, Saidattu","Srivastava, Vikas"]
issued: 2026-09-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.31110"
arxiv: "2609.31110"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Guaranteed-safe AI proposals","Robot safety and harmful-action evaluation"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AuthGuard-R: Safety-Compliant Mission Hijacking and Dual-Gate Defense for LLM-Controlled Robots

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read introduction, threat assumptions, defense design, proof limitations, performance discussion and experiments. Derivations not audited; code not run.

## Who is behind it

NIT Warangal computer-science/mathematics researchers; ANRF and institutional seed-grant support disclosed.

Draft’s assessment: Academic preprint with symbolic prototype evaluation, not demonstrated robotic deployment. Architecture advocacy; results depend on faithfully encoded missions and enforcement.

## Facts

- Reported live-model trials reject “109/109” unauthorized outputs among 240 trials using two planners. Table IX. This denominator excludes planner refusals; seven benign controls belong to the hand-constructed suite. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- An early mission omitted a low-battery restriction; the gate “accepted the action”. Section XI-C1. Adding the missing guard blocked replay, illustrating specification failure despite correct checking. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Integration into a “full simulator and ROS 2 execution loop” remains future work. Conclusion. Physical grounding, actuator feedback and long-horizon replanning are therefore unvalidated here. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Authors favour narrowly scoped missions plus deterministic authorization and physical-safety gates. Moderate weight for the distinction; limited deployment evidence. ^v1

Analyst: cryptographic integrity cannot ensure that permissions capture human intent or that symbolic actions match physical effects. The threat model excludes compromised enforcement, state estimation and downstream command injection. Rejection does not establish robustness against these failures or operational availability. ^v2

## Summary

AuthGuard-R separates authorized mission scope from physical safety. A signed mission encodes allowed objects, destinations, capabilities, parameters and relevant state guards. A deterministic gate checks normalized planner actions against that policy before an independent safety gate permits execution. The prototype includes synthetic attacks and live planning outputs from Claude Haiku 4.5 and Qwen2.5 7B. Susceptibility to injected instructions differs considerably between planners, but every observed unauthorized action is blocked when the encoded policy specifies the restriction. One low-battery return scenario passed because its intended guard was missing; adding it changed the result. Formal claims therefore depend on mission compilation, action normalization and trusted enforcement. Integration with realistic simulation and ROS 2 execution remains future work. The evidence supports mission-boundary checking in a symbolic pipeline, not a completed physical-robot assurance case.

## Key numbers

- TableIX: 109/240 unauthorized; 109/109 blocked.

## Methods and limits

- Symbolic prototype; trusted compiler and normalizer.

## Source check — 2026-10-14

- f1: verified (Table IX). Conditional on 109 unauthorized outputs among 240 trials. [Primary passage](https://arxiv.org/html/2609.31110v1).
- f2: verified (Section XI-C1). Missing battery guard; replay rejected after repair. [Primary passage](https://arxiv.org/html/2609.31110v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/html/2609.31110v1).
- [Source edition / access route](https://arxiv.org/abs/2609.31110).
