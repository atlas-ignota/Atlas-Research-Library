---
type: source
kind: report
title: "LELWD Publicizes Case Study on Foreign Hackers Targeting U.S. Utilities"
author: ["Littleton Electric Light and Water Departments"]
issued: 2025-03-14
publisher: "Littleton Electric Light and Water Departments"
link: "https://www.lelwd.com/wp-content/uploads/2025/03/LELWD-Publicizes-Case-Study-on-Foreign-Hackers-Targeting-US-Utilites.pdf"
accessed: 2026-10-14
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# LELWD Publicizes Case Study on Foreign Hackers Targeting U.S. Utilities

**Provenance.** Two-page first-party utility disclosure, found through searches for the named Littleton case and read in full. The separately published Dragos case study is vendor evidence, not a second version of this release.

**Who is behind it.** The affected municipal distribution utility, quoting General Manager Nick Lawler and identifying its new suppliers EvoLab and Dragos. It has direct operational knowledge and a reputational interest in reassuring customers and showing successful recovery. It repeats investigators' characterization of other victims without supplying their list.

## Facts

- FBI notification occurred in November 2023; investigators told LELWD "about 200 New England organizations were similarly affected" (p. 1). Firsthand account of notification, secondhand victim estimate as of November 2023; **organizations**, not 200 utilities, confirmed OT penetrations or a defined national total. ^f1
- The operator states: "By December 2023, the federal government and the hackers were off the system" (p. 1). Original operator eviction claim as of December 2023, published March 2025. ^f2
- CISA returned in August 2024 for a "two-week penetration test that showed the cybersecurity defenses working properly" (p. 1). Original operator description of a later test, not publication of CISA's test scope, findings or a continuing absence guarantee. ^f3
- Hackers apparently accessed a file server holding public records; "No customer-sensitive data was compromised" (p. 1). Original operator assessment as of March 2025; apparent access is not demonstrated process manipulation. ^f4
- The utility says its systems "do not have access to or control of the larger, critical electrical grid infrastructure" (p. 1). Same date; original description of this distribution operator's scope. It attributes entry to an unpatched firewall and says the former managed provider was terminated. ^f5
- It changed network architecture "to render unusable any system information potentially obtained by the hackers" (p. 2). Original operator report as of March 2025, without an engineering design or independent validation of every stolen credential/path. ^f6

## Views

- Lawler recommends other small utilities act on the threat and share lessons; he describes quick isolation and accelerated security work (p. 2). Confidence not quantified; operational experience supports the recommendation, while the release emphasizes reassurance. ^v1

## Summary

Littleton is a rare named U.S. operator with a public chronology of Volt Typhoon notification, observation, eviction and subsequent testing. FBI contacted it in November 2023, CISA helped monitor activity, and the utility says the intruders were off the system by December. A two-week CISA penetration test in August 2024 reportedly found defenses working. New monitoring and a redesigned architecture followed.

These statements establish a specific operator's remediation claim and a later test, with important limits. The release does not publish the test methodology or assert uninterrupted absence through October 2026. Apparent access to a public-record file server is not proof of control over pumps, breakers or the bulk grid. The utility expressly denies access/control of the larger critical grid and reports no compromised customer-sensitive data.

The release also carries an approximate victim estimate attributed to investigators: 200 New England organizations. An earlier APPA interview instead describes about 200 critical-infrastructure entities without that geographical qualifier. Neither gives names, sector shares, definitions or a national denominator. They should remain attributed accounts, rather than a synthesized count of 200 compromised utilities.

## Key numbers

- Notification November 2023; claimed eviction by December 2023 (pp. 1–2; f1–f2).
- Two-week CISA test in August 2024 (p. 1; f3).
- About 200 **New England organizations**, attributed to investigators (p. 1; f1).

## Methods and limits

First-party public statement, not the forensic report. No 300-day dwell figure is supplied here. Distinguish claimed eviction, penetration-test performance, OT adjacency and destructive effects. Compare [[Cybersecurity Wake-Up Call - Littleton utility attack]] for the intentionally prolonged investigative observation.
