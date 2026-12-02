---
type: "source"
kind: "article"
title: "Postmortem: TanStack npm supply-chain compromise"
author:
  - "Linsley, Tanner"
issued: "2026-05-11"
publisher: "TanStack"
link: "https://tanstack.com/blog/npm-supply-chain-compromise-postmortem"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 3
areas:
  - "AI infrastructure security"
topics: ["Package-registry compromise, removal and residual propagation"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
updated: "2026-05-15"
written-by: "gpt-6"
read-url: "https://tanstack.com/blog/npm-supply-chain-compromise-postmortem"
---

# Postmortem: TanStack npm supply-chain compromise

## Provenance
Original TanStack postmortem, issued 11 May and updated 15 May 2026. Retrieved with the prescribed helper; the original retains contradictions and open questions alongside its all-clear banner. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
TanStack maintainer Tanner Linsley gives an operator postmortem. It has direct incident access and an interest in reassuring users; raw logs, package signatures and remediation retests were not independently inspected.

## Facts
- The report describes 84 malicious versions across 42 packages and publication authenticated through the trusted-publisher binding despite the workflow's intended publish step failing to run. Exact excerpt: "84 malicious versions across 42"; "skipped because tests failed" (TL;DR; Timeline / Detonation). As of 2026-05-15. Original operator self-report. ^f1
- The supposedly read-only benchmark job could mutate shared caches through a separate authority. Exact excerpt: "Setting permissions: contents: read does not block cache mutation." (Root cause / 1. pull_request_target Pwn Request pattern). As of 2026-05-15. Original operator self-report. ^f2
- Detection was external; the response table reports full deprecation about 1h43 after first publish, versus a within-the-hour banner. Exact excerpt: "No internal alerting."; "All were deprecated within the hour" (Lessons learned / What could have been better; Status; Response timing). As of 2026-05-15. Original operator self-report. ^f3
- The 15 May all-clear coexists with unanswered cache-action, affected-download and maintainer-compromise questions. Exact excerpt: "These need answers before we close the postmortem." (Open questions). As of 2026-05-15. Original operator self-report. ^f4

## Views
- Linsley calls for internal publish monitoring and workflow hardening (Lessons learned); these are the operator's proposed improvements, without independent retest evidence in this article. ^v1

## Methods and limits
The root-cause narrative and outcome assurances contain tensions: the unaffected-Query claim coexists with a query-core removal entry, and full-scope deprecation timing differs from the banner. Neither unqualified assurance is adopted. Publisher authentication alone does not establish approval of the execution path or verification of signed provenance.
