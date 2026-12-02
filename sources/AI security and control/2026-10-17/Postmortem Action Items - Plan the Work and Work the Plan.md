---
type: source
kind: article
title: "Postmortem Action Items: Plan the Work and Work the Plan"
author: ["Lunney, John", "Lueder, Sue", "Beyer, Betsy"]
issued: 2017
publisher: "USENIX ;login:, Spring 2017, Vol. 42, No. 1"
link: "https://www.usenix.org/publications/login/spring2017/lunney"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Safety investigation recommendations and verified follow-through"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Postmortem Action Items: Plan the Work and Work the Plan

**Provenance.** Named article; read the [six-page original](https://www.usenix.org/system/files/login/articles/login_spring17_09_lunney.pdf), pp.40–45. Google's resource hub links an additional copy of the same work, not a second source. Public reading access established; a public republication licence was not established. Unavailable means reuse unverified, not confidential.

**Who is behind it.** Google SRE, incident-management program manager and SRE technical writer; informed practitioner account of their employer, not an independent audit.

## Facts

- Google requires user-visible-event postmortems to include "at least one P0 or P1 action item" (p.42). As of Spring 2017; original practice account. ^f1
- Figure 1 shows "high priority actions are closed more quickly"; open P1 and P3 items have similar average ages (p.42). As of 2017; original descriptive observation, without cohort size, services or observation years. ^f2
- Figure 2 describes "how we might track" one postmortem (p.42). As of 2017; illustrative burndown, not an observed completion-rate cohort. ^f3
- An item may close because it is "obsolete or infeasible" (p.42). As of 2017; original guidance. Closure need not mean implemented repair. ^f4

## Views

- Authors recommend owners, bounded deliverables, priority, tracking, reviews and executive attention (pp.41–44); experience-based, not experimentally tested. ^v1

## Summary

Separate investigation, mitigation, damage repair, detection and prevention. Tracking can expose unfinished work; neither plotting closure nor writing an action plan verifies prevention.

## Key numbers

No all-action completion fraction, disclosed sampling window or quantified recurrence reduction.

## Methods and limits

Priority comparison is descriptive; Figure 1 has no numerical y-axis tick labels. Figures 2–3 illustrate reporting. No repair-effectiveness audit. Service recovery time and action closure time are distinct.
