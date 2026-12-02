---
type: source
kind: post
title: "ICS Cybersecurity in 2026: Vulnerabilities and the Path Forward"
author: ["Forescout Research – Vedere Labs","Hulsebos, Rob","dos Santos, Daniel"]
issued: 2026-02-19
publisher: "Forescout"
link: "https://www.forescout.com/blog/ics-cybersecurity-in-2026-vulnerabilities-and-the-path-forward/"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["CVE and NVD vulnerability programme continuity","ICS vulnerability disclosure to deployed fix","Public cyber-defence capacity for critical infrastructure","Industrial compensating controls and exploit-rejection tests"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ICS Cybersecurity in 2026: Vulnerabilities and the Path Forward

**Provenance.** Original analysis of CISA and vendor disclosure data by Forescout and an industrial-security specialist; found by tracing reporting of advisory coverage.

**Who is behind it.** Vedere Labs is a vendor research team; Daniel dos Santos is Forescout's VP of research and Hulsebos identifies as an ICS/network specialist. The article explicitly promotes Forescout's vulnerability products. Dataset analysis is useful; marketing claims about product completeness are not independent validation.

## Facts

- It counts 508 CISA ICS advisories covering 2,155 CVEs in 2025: "508 ICS Advisories" (Key Findings). Original analysis using [ICS Advisory Project data](https://github.com/ICSAdvisoryProject); repository analysis not independently rerun here. ^f1
- In its vendor/CERT dataset, only 22% of 2025 vulnerabilities had a CISA advisory versus 58% in 2024: "only 22%" (Going Beyond CISA). 134 vendors had unmatched disclosures; 61% of unmatched vulnerabilities were high/critical. Original comparative analysis; not all worldwide vulnerabilities. ^f2

## Views

- Authors recommend broader vendor feeds because "a single point of failure" exists in reliance on the CISA/NVD ecosystem (Turning the Tide). No confidence interval; recommendation also supports their commercial offering. ^v1

## Summary

This supplies an advisory-output and coverage comparator. Higher CISA output can coexist with lower coverage of a growing disclosure population.

## Key numbers

Facts: 508 advisories/2,155 CVEs; matched coverage 22% versus 58%; 134 unmatched vendors; 61% high/critical among unmatched.

## Methods and limits

Historical advisories and 268 vendor/CERT sources; no independent replication, exposure weighting or causal analysis of staff cuts. Severity is not exploitation or physical consequence.
