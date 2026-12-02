---
type: source
kind: paper
title: "What bugs cause production cloud incidents?"
author: ["Liu, Haopeng", "Lu, Shan", "Musuvathi, Madan", "Nath, Suman"]
issued: 2019-05-13
publisher: "Proceedings of the Workshop on Hot Topics in Operating Systems"
link: "https://doi.org/10.1145/3317550.3321438"
doi: "10.1145/3317550.3321438"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Safety investigation recommendations and verified follow-through"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# What bugs cause production cloud incidents?

**Provenance.** Named study; read [author PDF](http://people.cs.uchicago.edu/~shanlu/paper/hotos19_azure.pdf); DOI verified. Page 1 restricts server posting: "requires prior specific permission"; full text unavailable for republication.

**Who is behind it.** Chicago researchers and Microsoft Research staff studying Microsoft; NSF and Microsoft support (Acknowledgments). Internal access improves detail; provider-specific tooling affects selection.

## Facts

- Detailed population: "112 incidents" caused by software bugs in Azure, March 5–September 5, 2018 (§2.1, PDF p.2). As of 2019; original internal-record study. Service count undisclosed; includes internal-only impacts. ^f1
- Incident resolution used mitigation in "56%" and code patches in 44% (§4, PDF p.5). As of 2019; original coding. ^f2
- Later patches may be "not tracked by the incident report" (§4, PDF p.5). As of 2019; explicit follow-through limitation. ^f3
- Figure 3 gives "normalized resolving time" relative to the median, not absolute hours (PDF p.5). As of 2019; original measurement. ^f4

## Views

- Authors favor research automating mitigation, alongside bug prevention (§§4–5); proposal, not demonstrated permanent repair. ^v1

## Summary

The study examines bug mechanisms and immediate restoration. Its broader initial survey finds software bugs account for roughly 40% of high-severity incidents (§1.2); the detailed 112-case denominator is narrower.

## Key numbers

- 56% mitigation versus 44% patching: incident-resolution categories, not eventual fix completion.

## Methods and limits

Selection requires actionable service changes and adequate cause descriptions; severity blocks new features pending resolution. The paper does not separately operationalize detection and durable-repair times or link promises to later completion and recurrence.
