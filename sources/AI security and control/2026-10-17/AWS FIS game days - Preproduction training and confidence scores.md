---
type: "source"
kind: "post"
title: "Learn from AWS Fault Injection Service team’s approach to Game Days"
author: ["Sheu, Iris","Kozo, Edin"]
issued: "2025-07-31"
publisher: "AWS Cloud Operations Blog"
link: "https://aws.amazon.com/blogs/mt/learn-from-aws-fault-injection-service-team-approach-to-game-days/"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Incident-response exercises and verified corrective action"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Learn from AWS Fault Injection Service team’s approach to Game Days

**Provenance.** Read AWS's own FIS team account, found through searches for measured internal GameDay results.

**Who is behind it.** AWS staff promoting a service they build; one author is an FIS product manager. Self-evaluation with product-marketing interests.

## Facts

- Tests use a "pre-production environment" (Game day preparation), not customers' production workloads. Operators are unaware of the test plan; real escalation staff may be paged. Original, July 2025. ^f1
- Authors report an "average 2.7 point improvement" in subjective operator confidence on a 1–10 before/after scale (Lessons Learned). Original, July 2025. ^f2
- Exercise execution fell "from days to hours", enabling weekly cadence (Run frequently). Original, July 2025; this is exercise-running time, not real-incident recovery time. ^f3

## Views

- Authors recommend recurring tests, runbook fixes and tracking mitigation time; those recommendations are not published mitigation outcomes. ^v1

## Summary

An instrumented preproduction rehearsal programme, useful for training evidence and separating operational exercises from tabletop discussion.

## Key numbers

- Confidence +2.7/10; weekly cadence.

## Methods and limits

- No sample size, variance, control group, defect-discovery denominator or later-outage study. Confidence is a subjective endpoint. This account does not establish that all AWS game days use this environment.
