---
type: source
kind: report
title: "M-Trends 2013: Attack the Security Gap"
author: ["Mandiant"]
issued: 2013
publisher: "Mandiant"
link: "https://www.slideshare.net/slideshow/mtrends-2013-attack-the-security-gap/62161724"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# M-Trends 2013: Attack the Security Gap

**Provenance.** Original Mandiant report read through FireEye's SlideShare upload, principally printed pp.8–9. Found by tracing the 2018 report's retrospective statistic; the platform's AI-generated description was excluded.

**Who is behind it.** Incident-response vendor reporting its own selected cases, with a commercial interest in continued monitoring.

## Facts

- Of clients handled in 2012, 38% "were attacked again once the original incident was remediated" (p.8). Original service-case aggregate; recurrence is described as attacks, without a success-only definition. ^f1
- Mandiant recorded "over one thousand attempts to regain entry" (p.8; 2012 investigations). Original attempt count, not successful entries or unique victims. ^f2

## Views

- Mandiant recommends continuous incident response, reasoning that espionage objectives persist after eviction (p.9). No quantified confidence. ^v1

## Summary

The report supplies an explicitly post-remediation recurrence statistic, but does not separately count successful renewed access, surviving access, or new attackers. The passages read provide no cohort size or common follow-up duration.

**Library interpretation.** This distinction changes the question the number can answer. A company can evict an intruder successfully and still receive another malicious email. Counting that attempt would show persistent attacker interest, while saying little about whether the original cleanup worked. Conversely, an intruder who retained a credential might not produce a separately recognized attack for months.

For an AI-agent stop exercise, the equivalent distinction is between a new attempt to obtain execution and a surviving capability to execute. The first asks whether the defender can repel renewed activity; the second asks whether the asserted stop ever held across its stated boundary. Both matter, but pooling them would obscure the failure of interest.

The useful research design starts with a recorded closure time and scope, then follows that same scope for later unauthorized activity. Investigators would need to attribute recurrence to residual access, a reused initial weakness, an independent new weakness, or an unresolved cause. They should also retain organizations whose observation ended early. This report motivates that design; it cannot populate all of its outcome categories.

## Key numbers

- 38% post-remediation re-attacks; over 1,000 attempts (^f1–^f2, p.8).

## Methods and limits

Selected consulting cases; missing denominator count, follow-up window and attempt/success split. Not a measured failed-eviction probability.
