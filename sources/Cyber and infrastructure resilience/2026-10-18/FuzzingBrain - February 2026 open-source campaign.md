---
type: "source"
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "62 Vulnerabilities, 26 Projects, 36 Patches: FuzzingBrain's Open Source Security Campaign"
author: ["All You Need Is A Fuzzing Brain Research Team"]
issued: "2026-02-06"
publisher: "FuzzingBrain"
link: "https://fuzzingbrain.github.io/posts/zero-day-vulnerability-discoveries.html"
tier: 2
---

# 62 Vulnerabilities, 26 Projects, 36 Patches: FuzzingBrain's Open Source Security Campaign

**Provenance.** Read the full dated team campaign report and its industrial-project status table, following the open62541 patch link. This is a distinct work from the existing April [[Spring 2026 Campaign Update - FuzzingBrain]].

**Who is behind it.** The fourth-place AIxCC team's own post-competition campaign, with no individual byline displayed. Counts, severity and false-positive claims are self-reported; selected linked upstream records allow spot checks.

## Facts

- The team reports 62 discoveries across 26 projects; "43 have been confirmed by maintainers" and "36 have already been patched in upstream releases" (From Competition to Real-World Impact). Original as-of-February 6, 2026 campaign claims, not independently audited totals or autonomous-patch counts. ^f1
- The industrial table marks OPC-UA PubSub JSON decoder assertion failure "Fixed", but OPC-UA EventFilter null dereference, two V2xHub stack overflows and Libmodbus short-request read "Submitted" (Other Projects). Original February snapshot. These labels must not be upgraded to confirmed/merged. ^f2
- The six fixed CUPS items include "API misuse in fuzz_ppd_gen_conflicts" and an allocation mismatch in fuzz_array (Popular Open Source Projects). Original report; harness defects are mixed with application defects, so the aggregate is not a clean count of exploitable production vulnerabilities. ^f3

## Views

- The team argues correct harnesses, API-compliant inputs, production reachability and threat-model fit are needed before filing. It attributes slower responses in some projects to limited maintenance/fuzzing capacity (Lessons); no controlled causal analysis. ^v1

## Summary

A research team continued running its system on real software after the competition, then reported findings to maintainers. The named targets span parsers, runtimes, printers and industrial protocols. This provides a concrete transition path through existing disclosure and review processes, without showing that maintainers operated the CRS themselves.

Industrial targets are particularly useful because their statuses differ. The claimed OPC-UA fix can be checked against an upstream commit; transportation and Modbus candidates remained submissions in this dated snapshot. The report's overall confirmation and fix counts cannot all be treated as security vulnerabilities patched autonomously.

## Key numbers

- Sixty-two discoveries; forty-three maintainer confirmations; thirty-six upstream fixes claimed.
- Published severity categories sum to 57, below 62; classification completeness is unexplained.

## Methods and limits

- Team-operated campaign and selected disclosures; no independent false-positive denominator or deployment audit.
- [[open62541 - FuzzingBrain PubSub JSON fix merged]] independently supports one industrial-code contribution.
- Do not mix this dated cohort with live dashboard totals or the April update.
