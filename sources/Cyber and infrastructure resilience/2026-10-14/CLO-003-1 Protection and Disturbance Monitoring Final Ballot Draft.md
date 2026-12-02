---
type: "source"
kind: "standard"
title: "CLO-003-1 – Computational Load Protection Coordination & Disturbance Monitoring"
author: ["North American Electric Reliability Corporation"]
issued: "2026"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/projects/2026-02/final-ballots/project-2026-02-computational-loads-clo-003-1-standard-final-clean.pdf"
report-number: "CLO-003-1; October 2026 final ballot draft"
accessed: "2026-10-14"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# CLO-003-1 – Computational Load Protection Coordination & Disturbance Monitoring

**Provenance.** October final ballot draft from [Project 2026-02](https://www.nerc.com/standards/reliability-standards-under-development/2026-02-computational-loads); read applicability, disturbance-recording R1–R8 and protection-coordination R9–R10, and its [implementation plan](https://www.nerc.com/globalassets/standards/projects/2026-02/final-ballots/project-2026-02-computational-loads-clo-003-1-implementation-plan-final-clean-1.pdf).

**Who is behind it.** NERC drafting team. This is an evidence/coordination standard proposal, not a deployed independent protection design.

## Facts
- The draft requires event, fault and dynamic-disturbance records at covered sites. Quote: "sequence of event recording" (p.4, R1; R2–R6). As of 2026-10-14; original proposed requirement. ^f1
- Dynamic disturbance outputs would be recorded at least 60 times/second, with at least 960-Hz input sampling. Quote: "60 times per second" (p.6, R5). Same draft; original proposed rates. ^f2
- Records would be retrievable for 20 days and supplied within 15 days of a request unless extended. Quote: "20 calendar days" (p.7, R7). Same draft; original proposed deadlines. ^f3
- Settings coordination would identify and resolve issues before implementation. Quote: "prior to implementation" (p.8, R9–10). Same draft; original proposed process. ^f4

## Views
- The drafting team proposes visibility and coordinated settings so operators can diagnose disturbances and protection works in its intended sequence. Neither the purpose nor these requirements specifies a minimum voltage/frequency ride-through curve. ^v1

## Summary
This would make currently hidden customer-side responses more observable and integrate protection-setting changes across the interconnection. It assigns data duties to whoever owns the relevant equipment, including utility or generator owners, rather than assuming the computational-load owner owns every transformer. The proposed implementation delay is material to near-term risk.

## Key numbers
- Proposed R1–8 recording compliance: 36 months after effectiveness for existing sites; for later sites, the later of 15 months after effectiveness or in-service date. R9–10: nine months (implementation plan pp.3–4). Extensions may be requested under specified conditions (p.5).

## Methods and limits
- Draft, not federal approval or installed monitoring. The plan's April 2027 date is an example, not a promised effective date.
