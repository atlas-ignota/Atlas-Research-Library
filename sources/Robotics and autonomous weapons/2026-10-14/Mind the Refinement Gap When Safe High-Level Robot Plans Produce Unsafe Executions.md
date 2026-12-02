---
type: source
kind: paper
title: "Mind the Refinement Gap: When Safe High-Level Robot Plans Produce Unsafe Executions"
author: ["Das, Stabak","Ranjan, Priyesh","Li, Xiangfang","Qian, Lijun"]
issued: 2026-10-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.02662"
arxiv: "2610.02662"
accessed: 2026-10-14
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["Robotics and autonomous weapons"]
topics: ["Guaranteed-safe AI proposals", "Humanoid robot functional safety and certification"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Mind the Refinement Gap: When Safe High-Level Robot Plans Produce Unsafe Executions

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 3 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read full paper and result tables; code not independently run.

## Who is behind it

Prairie View A&M CREDIT/ECE researchers; US Army Research Office and NSF support disclosed.

Draft’s assessment: Preprint supported by US Army Research Office and NSF. Strong diagnostic construction; selected cases cannot estimate deployment failure prevalence.

## Facts

- Controlled testing uses “28 fixed-plan cases”: twelve targeted abstraction cases and sixteen controls. §1. All targeted cases produce surface/refined disagreement; controls behave as expected. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- End-to-end testing runs “one trial” for each of fourteen cases. §3. Table 1 reports two false-safe results, two blocked challenges, five control passes and five checker errors. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Authors explicitly exclude “physical execution”. §1. These are static-graph planning/verification experiments, not robot injury tests. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Authors recommend execution-aware trace contracts and deterministic refinement before verification. If the route is uncertain, verify feasible refinements or abstain. Moderate weight as an architectural design lesson; no demonstrated general real-world guarantee. ^v1

Analyst: semantic grounding can be correct while an incomplete monitored representation conceals execution effects. Formal verification claims should therefore specify which execution semantics are covered. Interface errors must remain visible rather than disappearing from success denominators. Reported sub-millisecond checking excludes planning, grounding and graph construction. ^v2

## Summary

The audit tests whether a monitor’s accepted high-level action list remains safe when hidden navigation is expanded. It holds each LTL rule fixed and compares surface with graph-refined traces, isolating abstraction from specification errors. All targeted constructed cases disagree; controls behave correctly. A separate natural-language pipeline produces two false-safe outcomes, with checker errors retained as interface failures. The diagnosis is that correct logic can verify an incomplete representation. Authors propose deterministic execution-aware refinement, or verification of feasible refinements when a route is uncertain. These static-graph experiments exclude dynamics, sensing, collision avoidance and physical robots, so they establish a monitoring boundary rather than deployment injury rates or complete safety guarantees.

## Key numbers

- 28controlled cases:12targeted/16controls (§1,Table1).
- 14end-to-end cases:2false-safe,2blocked,5control passes,5errors (Table1).
- Mean checking0.54→0.69ms after refinement (§4).

## Methods and limits

- One end-to-end trial per case; selected static graphs; reported checking time excludes the whole autonomy pipeline.

## Source check — 2026-10-14

- f1: verified (§1 Introduction). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2610.02662v1).
- f2: verified (§3 Protocol and test scenarios). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2610.02662v1).
- f3: verified (§1, final scope paragraph). Quote and surrounding claim hold in primary text. [Primary passage](https://arxiv.org/html/2610.02662v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/html/2610.02662v1).
- [Source edition / access route](https://arxiv.org/abs/2610.02662).

## Library full text — 2026-10-14

Read the library full text. Five-page CC BY 4.0 conversion; Table 1 and equations require consulting the linked PDF for layout.
