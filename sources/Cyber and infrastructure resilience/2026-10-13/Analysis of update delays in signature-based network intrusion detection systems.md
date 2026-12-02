---
type: "source"
accessed: 2026-10-15
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial compensating controls and exploit-rejection tests"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Analysis of update delays in signature-based network intrusion detection systems"
author: ["Gascon, Hugo", "Orfila, Agustin", "Blasco, Jorge"]
issued: 2011-11
publisher: "Computers & Security"
link: "http://dx.doi.org/10.1016/j.cose.2011.08.010"
doi: "10.1016/j.cose.2011.08.010"
tier: 1
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
csl-type: journal-article
oa-url: "http://hdl.handle.net/10016/12710"
oa-version: "acceptedVersion"
---

# Analysis of update delays in signature-based NIDS

**Provenance.** Read [11-page author manuscript](https://hugogascon.com/publications/2011-cose.pdf); [accepted version](https://www.jorgeblascoalis.com/assets/papers/gascon2011analysis.pdf) verifies DOI. Page references below concern the eleven-page version.

**Who is behind it.** Carlos III University of Madrid computer-security researchers; historical Snort/OSVDB analysis.

## Facts
- The sample excludes modifications: "only new rules are considered" (§3.3, p.4). Original analysis of November 2007–August 2010 releases. ^f1
- Table 3 labels "Median (50%, days)" and reports CVE-relative 27 days, n=3,032; exploit-relative 145.5 days, n=658 (p.9). Same study; original linked-reference delays. ^f2

## Views
- Authors warn signature development delays matter for security policy; no ICS-specific forecast or quantified future confidence. ^v1

## Summary
This is a historical timing comparator, not an industrial benchmark. Library inference: conditional-on-existing-rule sampling omits vulnerabilities that never obtain coverage. Reference-date choice also changes the clock. A contemporary replication needs all eligible ICS CVEs, unresolved cases and subscription access dates before anyone can infer typical protection speed.

## Key numbers
- CVE median 27, mean 236.66 days; patch-relative median 160 days, n=1,730 (Table 3).

## Methods and limits
Matched database references; excludes updated rules. No ICS subgroup, installation timestamps or attack-block tests. Bibliography and retraction verification pending.

## Full-text upkeep — 2026-10-14

Eleven-page author manuscript retrieved; no permissive reproduction license established.

Checked route: [https://hugogascon.com/publications/2011-cose.pdf](https://hugogascon.com/publications/2011-cose.pdf). The library does not contain a new complete reproduction from this pass.
