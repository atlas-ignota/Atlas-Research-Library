---
type: source
kind: standard
title: "CIP-102-1 — Cyber Security — BES Cyber Services and Systems Identification (Informal Draft 1)"
author: ["North American Electric Reliability Corporation"]
issued: 2026-07-08
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/projects/2023-09/informal-posting-2/project-2023-09_cip-102-1_clean_070726.pdf"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Bulk-power cloud services and shared responsibility"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CIP-102-1 — Cyber Security — BES Cyber Services and Systems Identification (Informal Draft 1)

**Provenance.** July 2026 clean informal draft. Read definitions, applicability, R1–R2 and Attachment1; technical-rationale claims are not substituted for requirements. Current project posting is not approval.

**Who is behind it.** Project 2023-09 drafting team. This source is authoritative for its proposed wording only.

## Facts

- R1 identifies high/medium/low BCSS and associated support categories before use; R2 requires review and senior approval "at least once every 15 calendar months" (p. 7). As of July 2026; original draft. Low-impact R1.3 names BCSS without matching R1.1.2/R1.2.2 associated-service enumeration. ^f1
- BCSS definitions include systems adversely affecting operation "within 15 minutes" and disallow counting redundancy to screen away adverse impact (p. 2). As of July 2026; original proposed definition, not a guaranteed fallback duration. ^f2

## Views

- The design moves identification from physical hosting sites toward reliability services/functions, retaining impact ratings (Attachment1, pp. 16–19). This can include hosted operations, protection and restoration scope; it does not itself require independent local operation. ^v1

## Summary

CIP-102 is the entry point for the 100-series. R1 requires identification before use, including supporting access-control, security-monitoring, other-security and protected services for high/medium BCSS. Attachment1 uses operator functions and existing generation/transmission criteria. Distribution-provider applicability expressly includes protection systems, remedial action/load-shedding and cranking paths from blackstart resources (pp. 4–5). That scoping does not amount to specifying their independent implementation.

MRO NSRF/ATC's later concern is narrower than saying all transmission-owner control was deleted: the draft still names TOs, but uses performance of reliability tasks in high/medium criteria, potentially missing entities whose relevant property is capability to control (comments pp. 226,231). Attachment1 low criterion3.1 still includes capability language (p. 18). This wording difference requires resolution; it is not proof that every TO control centre escapes regulation.

## Key numbers

- 15-month review/approval ceiling: R2, p. 7. 15-minute adverse-impact screen: definition, p. 2. Neither specifies autonomous survival endurance.

## Methods and limits

Textual scope comparison; no operating-system inventory or aggregate-cloud exposure census. Inherited references to older standard numbers and unchanged violation-severity material remain in the draft. No table-derived capacity threshold is relied on here.
