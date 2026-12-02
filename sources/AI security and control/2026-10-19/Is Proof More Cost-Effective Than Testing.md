---
type: source
kind: paper
title: "Is proof more cost-effective than testing?"
author: ["King, Steve", "Hammond, Jonathan", "Chapman, Rod", "Pryor, Andy"]
issued: 2000
publisher: "IEEE Transactions on Software Engineering"
link: "http://dx.doi.org/10.1109/32.879807"
doi: "10.1109/32.879807"
accessed: 2026-10-19
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
tier: 2
areas: ["AI security and control"]
topics: ["Cost and effort of high-assurance software development"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Is Proof More Cost-Effective Than Testing?

**Provenance.** Read [published PDF](https://cse.msu.edu/~cse814/Readings/IsProofMoreEffectiveThanTesting.pdf); visually checked Table 1, p.680. `bib` verified DOI; expanded authors from byline.

**Who is behind it.** York researcher and Praxis project engineers, including the manager and formal-methods lead; SPARK commercial interests.

## Facts

- SHOLIS total effort was "19 person-years" (p.680). Original project accounting, reported 2000. ^f1
- The reported "133,000 lines of code" includes annotations/blanks; Ada declarations plus statements total 27,000 (p.677). Original count, 2000. ^f2
- Table 1's "Effort (%)" column allocates Z proof 2.5%, code proof 4.5%, unit testing 25%, system validation 9.5%; respective shares of discovered faults are 16%, 5.25%, 15.75%, 21.5% (p.680, visually checked). Original project records, 2000. ^f3

## Views

- King and colleagues favor early proof, while calling this "commercial software development and not a scientific experiment" (p.683). ^v1

## Summary

Proof and testing coexist in one measured project; this is no matched replacement experiment. Critical software followed UK MOD IDS 00-55/00-56 SIL4, other software approximately SIL3 (p.676), not IEC 61508 certification. Phase order and overlap confound fault-finding comparisons.

## Key numbers

- Proof: 7% of total effort (^f3); no monetary or calendar-overrun figure.

## Methods and limits

One project; no conventional-development counterfactual.

## Full-text availability

The PDF states "Authorized licensed use limited to" Michigan State University and "Restrictions apply" (p.675). No redistribution copy made.
