---
type: source
kind: post
title: "Update on Mercor security incident"
author: ["Mercor"]
issued: 2026-06-25
publisher: "Mercor"
link: "https://www.mercor.com/blog/update-on-mercor-security-incident/"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI infrastructure identity and supplier compromises"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Update on Mercor security incident

**Provenance.** Original company update found through incident searches; full page read.

**Who is behind it.** Affected company describing its own investigation with Mandiant and Latacora; no underlying forensic report.

## Facts

- Mercor confirms a late-March 2026 attack through "compromised versions of LiteLLM" designed to steal credentials (What happened). Original June 25 account. ^f1
- It says notification of affected experts was occurring "on June 25 and June 26" (What the investigation found). Same publication; notification schedule, not first awareness. ^f2
- Response includes dependency audits, credential rotation, tighter cloud/network controls, penetration tests and "24/7 managed detection and response" (What we’ve done). Self-reported June 25 adoption. ^f3

## Views

- Mercor attributes limited customer impact partly to customers working on their own platforms; it also claims "No employee data was affected" (What the investigation found). June 25 company findings, without client-level evidence. ^v1

## Summary

The completed-investigation account confirms compromise while distinguishing expert, customer and employee information. It reports limited customer impact and resumed/increased lab work, but supplies neither affected-expert counts nor independently confirmed customer outcomes.

## Key numbers

Notification dates and continuous-monitoring claim: f2–f3.

## Methods and limits

Read alongside the more precise [[Mercor consumer breach notice - June 2026]] and Washington filing. Do not turn attacker-advertised data volumes into verified losses.

## 2026-10-19 importer check - codex-1 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Mercor Security Incident - Contractor Compromise and Platform Boundaries.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: HTML company update.

**Who is behind it.** Affected platform operator's reputational/customer-facing statement. Names Mandiant, Latacora and law enforcement help; no independent forensic report supplied.

### Facts

- Mercor says compromised LiteLLM versions were designed to exfiltrate credentials in March 2026. Exact excerpt: "designed to exfiltrate credentials from any system that installed them" (What happened). As of 2026-06-25, describing March 2026. Affected company's own investigation account. ^c1imp-20261019-19-f1
- Expert notification was being conducted June 25–26 despite investigation being complete. Exact excerpt: "notifying these individuals directly on June 25 and June 26" (What the investigation found — Experts). As of 2026-06-25. Original vendor statement of notification process, not independent verification. ^c1imp-20261019-19-f2

### Reading limits

Complete short company update and footer read; no linked/private forensic material.
