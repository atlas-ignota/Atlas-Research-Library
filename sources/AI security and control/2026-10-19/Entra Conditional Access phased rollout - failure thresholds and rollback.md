---
type: source
kind: webpage
title: "Conditional Access Optimization Agent phased rollout"
author: ["Microsoft"]
issued: 2026-05-28
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/entra/security-copilot/conditional-access-agent-optimization-phased-rollout"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Automated security actions authority and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Conditional Access Optimization Agent phased rollout

**Provenance.** Original rollout guide, full article read; displayed update May 28, 2026. Followed from the agent settings documentation.

**Who is behind it.** Microsoft specifies its own staged policy-deployment controls; no empirical lockout or recovery statistics.

## Facts

- Rollout has "five distinct phases" and requires at least five groups; original report-only policy remains (How it works). Original design as read October 19, 2026. ^f1
- Administrators use "Move to next phase" or "Roll back to previous phase" (Administrator executes the approved rollout plan). Advancement is a documented operator action, not an autonomous expansion guarantee. As read October 19, 2026. ^f2
- If "more than 10%" of sign-ins are blocked during a phase, rollout is "immediately paused" and the administrator notified (Built-in safeguards). Original threshold statement, as read October 19, 2026. ^f3
- The FAQ separately says success "below 90%" stops rollout and the enabled policy is "placed back into report-only mode". Original recovery-state statement; measurement window and acknowledgement latency unspecified. As read October 19, 2026. ^f4

## Views

- Microsoft argues staged groups reduce widespread disruption; the guide offers no comparative result. ^v1

## Summary

The agent proposes group sequencing; administrators approve deployment and advance phases. The guide documents a response to excessive sign-in failures, including returning enforcement to report-only mode. This is stronger than generic version history or a recommendation to roll back.

## Methods and limits

Two safeguard descriptions preserved separately. No measured cancellation/restoration bound; threshold denominator is sign-ins, not users or devices.
