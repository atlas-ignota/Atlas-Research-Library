---
type: "source"
kind: "post"
title: "The zero-days are numbered"
author: ["Holley, Bobby"]
issued: "2026-04-21"
publisher: "Mozilla"
link: "https://blog.mozilla.org/en/firefox/ai-security-zero-day-vulnerabilities/"
accessed: "2026-10-14"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes", "AI security remediation workflows and verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The zero-days are numbered

**Provenance.** Read Mozilla's first-party account of testing Mythos Preview on Firefox.

**Who is behind it.** Firefox CTO Bobby Holley; a recipient of privileged access describing Mozilla's own success, with an optimistic stance.

## Facts
- Firefox 150 shipped repairs for Mythos findings: "fixes for 271 vulnerabilities identified during this initial evaluation" (opening). As of April 21, 2026; original maintainer account. ^f1
- Earlier Opus work yielded "22 security-sensitive bugs in Firefox 148" (opening). Same date; repeats Mozilla's [March account](https://blog.mozilla.org/en/firefox/hardening-firefox-anthropic-red-team/), also read. These are separate release cohorts. ^f2

## Views
- Holley expects cheap discovery to erode attackers' advantage; modular, human-comprehensible software underpins his reasoning. Strongly expressed, unquantified confidence. ^v1

## Summary
A named open-source maintainer applied a restricted model, validated findings and shipped a large patch cohort. The report describes concentrated staff effort and reprioritization.

## Key numbers
- 271 fixes in Firefox 150; earlier 22 in Firefox 148.

## Methods and limits
- No total candidates, rejection rate, cost or staffing hours. Shipped fixes do not establish user installation coverage or elimination of exploit risk.
