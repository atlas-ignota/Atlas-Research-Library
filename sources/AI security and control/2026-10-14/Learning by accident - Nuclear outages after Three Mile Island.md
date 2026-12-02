---
type: "source"
kind: "paper"
title: "Learning by accident? Reductions in the risk of unplanned outages in U.S. nuclear power plants after Three Mile Island"
author: ["David, Paul A.","Maude-Griffin, Roland","Rothwell, Geoffrey"]
issued: "1996-09"
publisher: "Journal of Risk and Uncertainty"
link: "http://dx.doi.org/10.1007/BF00057867"
doi: "10.1007/bf00057867"
accessed: "2026-10-14"
license: "http://www.springer.com/tdm"
tier: 2
areas: ["AI security and control"]
topics: ["Peer safety bodies and transfer of the INPO model"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Learning by accident? Nuclear outages after Three Mile Island

**Provenance.** Read original article's data, methods, results and discussion passages in §§1–4 and Table 1 via [Rothwell's uploaded journal copy](https://www.researchgate.net/publication/5152139_Learning_by_Accident_Reductions_in_the_Risk_of_Unplanned_Outages_in_US_Nuclear_Power_Plants_after_Three_Mile_Island). Found by following Taylor/Wolak's citation. Bibliography verified with the supplied helper.

**Who is behind it.** Stanford-affiliated researchers; David also lists Oxford. NSF-supported research (p.196), not an INPO evaluation of itself.

## Facts

- Dataset: 47 plants, 1976–1991, "5349 operating spells" (§1, p.179; Table 1, p.180). Original empirical analysis, published 1996. ^f1
- Compared with 1976–1979, mean outage hazard was 0.80 (95% CI 0.73–0.87) in 1980–1985: "20% decline" (§3, p.185). Original model estimate. ^f2
- For 1986–1991, relative hazard was 0.51 (95% CI 0.46–0.56), "nearly 50%" lower (§3, p.185). Original estimate; outage hazard, not meltdown probability. ^f3

## Views

- Authors judge combined post-TMI reforms a plausible major explanation, but say: "Our results cannot provide a definitive answer to this question." (§4, p.193). Their inference rests on timing and larger improvements in initially risky plants. ^v1

## Summary

Cox hazards account for plant/period effects and maintenance-related spell characteristics. Most sampled unplanned outages began with scrams, motivating the safety proxy. NRC and INPO reforms occurred together.

Library inference: this is stronger outcome evidence than a simple before/after success story, but a poor basis for pricing the effect of a confidential rating. An AI pilot needs an outcome independent of its reviewers' own grade. Recurrence of specified failures, verified correction and adverse events should be distinguished from model capability and uptime. The study also warns against extrapolating improved routine operation to rare catastrophic failure without testing the intervening mechanisms.

Another library inference concerns the comparator. A developer that volunteers for review may already differ from a nonparticipant in its resources, risk exposure and management attention. Comparing their subsequent incident counts would therefore not automatically measure the review's contribution. Within a pilot, staged implementation or carefully documented before/after correction tests could make narrower claims assessable. The nuclear paper motivates attention to operational exposure and preexisting risk; it cannot supply AI outcome definitions. Particularly, simulated unsafe behavior, production incidents and public complaints should not be pooled into one apparent safety rate without a justified relationship between them.

## Key numbers

- 47 plants; 5,349 spells; relative hazards 0.80 and 0.51 (f1–f3).

## Methods and limits

Observational period comparison; no randomized or separately identified INPO-rating intervention. The helper's TDM-license URL is not an open redistribution license; no full text reproduced.
