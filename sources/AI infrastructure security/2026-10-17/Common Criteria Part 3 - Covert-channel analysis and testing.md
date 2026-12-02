---
type: "source"
kind: "standard"
title: "Common Criteria for Information Technology Security Evaluation, Part 3: Security assurance requirements, Version 2.3"
author: ["Common Criteria Maintenance Board"]
issued: "2005-08"
publisher: "Common Criteria Recognition Arrangement"
link: "https://www.commoncriteriaportal.org/files/ccfiles/ccpart3v2.3.pdf"
report-number: "CCMB-2005-08-003"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Common Criteria for Information Technology Security Evaluation, Part 3: Security assurance requirements, Version 2.3

**Provenance.** Official PDF, targeted §19.1; compared with [v3.1 Revision 5, April 2017, Part 3](https://www.commoncriteriaportal.org/files/ccfiles/CCPART3V3.1R5.pdf), §17, retained here as another edition.

**Who is behind it.** Intergovernmental evaluation framework. Assurance activities differ by edition and selected package.

## Facts

- AVA_CCA.1–3 require documented capacities, assumptions and estimation "based on worst case scenarios"; the levels increase from informal to systematic to exhaustive search (v2.3, pp.175–178). Original requirements, 2005. ^f1
- Evaluators "selectively validate" through testing; §19.1 explicitly says this need not demonstrate the entire analysis. Without information-flow SFPs in the target the family is "no longer applicable" (v2.3, p.175). Original scope, 2005. ^f2
- The later edition places assessment in AVA_VAN; its application note explicitly includes covert-channel capacity estimation via engineering or "actual test measurements" (v3.1 R5, §17, p.182). Original guidance, 2017. ^f3

## Views

- The later edition gives general vulnerability assessment room for channel-specific methodologies (§17). No universal acceptable rate follows. ^v1

## Summary

The older family requires estimates and selective experimental validation. The later structure uses AVA_VAN; functional capacity assignments must still be checked separately.

## Key numbers

Three AVA_CCA levels; no numeric rate limit here.

## Methods and limits

Targeted historical-edition comparison, not a claim about CC:2022.
