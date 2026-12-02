---
type: "source"
kind: "paper"
title: "Price of Anarchy of Algorithmic Monoculture"
author: ["Kleinberg, Robert","Sinanaj, Erald","Tardos, Éva"]
issued: "2026-04-01"
publisher: "arXiv"
link: "https://arxiv.org/abs/2604.00444"
arxiv: "2604.00444"
accessed: "2026-10-13"
tier: 2
areas: ["Epistemics and persuasion","AI policy and governance"]
topics: ["Algorithmic monoculture and collective diversity"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Price of Anarchy of Algorithmic Monoculture

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read main model, theorems, proof sketches and limitations; appendix proofs not fully audited. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Theoretical preprint, partly AFOSR/ONR funded. Valuable conditional result, not empirical calibration of hiring markets.

## Facts

- Firms share unknown cardinal candidate values and choose ranking advice under sequential allocation. "shared but unknown cardinal preference" (Section 3). As of 2026-04-01; original. [Source checked](https://arxiv.org/html/2604.00444v1). ^f1
- Consistent advice bounds the ratio of optimal-profile to worst-equilibrium expected welfare by two. "above by 2" (Theorem 4.1 / Section 3 utility definition). As of 2026-04-01; original. [Source checked](https://arxiv.org/html/2604.00444v1). ^f2

## Views

- Kleinberg and colleagues interpret the result as reassuring about monoculture. Weight the theorem within its assumptions; their judgment that the residual risk is modest is evaluative. ^v1

## Summary

Kleinberg, Sinanaj and Tardos model firms choosing algorithmic or private ranking advice before hiring from a candidate pool. Firms share unknown cardinal preferences, each hires once and allocation proceeds in a random sequential order. Distinct advice technologies are independent conditional on candidate values. The setting constrains firms to take the highest remaining candidate in their sampled ranking, making the strategic decision the choice of advice rather than unrestricted candidate selection.

Under stochastic consistency of the advice space, Theorem 4.1 bounds the price of anarchy by two. Equilibrium expected welfare is therefore at least half the expected welfare of the optimal advice-choice profile. The guarantee concerns expectations over the model's randomness, not every realized matching, and its comparator is not an omniscient planner with perfect candidate information. The bound is asymptotically tight; abandoning ranking consistency can permit losses that increase with the number of firms. This makes the assumption part of the substantive result rather than a disposable technical qualifier.

The authors regard the conditional bound as reassuring about monoculture in this market. Aggregate firm utility omits applicant welfare, distributional fairness and correlated systemic failure. Shared preferences, unit hiring and sequential allocation also differ from many real markets. The result cannot bound broader safety consequences of AI concentration or substitute for empirical calibration.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Consistent advice bounds the ratio of optimal-profile to worst-equilibrium expected welfare by two. (Theorem 4.1 / Section 3 utility definition; see Facts).

## Methods and limits

The theorem relies on shared values, stochastic consistency, and obedience-constrained allocation. Analyst: a worst-case 50% welfare loss can matter. Shared candidate values, sequential hiring and constrained advice choices differ from heterogeneous employers and applicants. Aggregate firm utility omits distributional fairness, applicant welfare and correlated systemic failure. This does not bound AI concentration risks.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2604.00444v1); checked passages are linked individually in Facts.
- [Draft edition or publisher page](https://arxiv.org/html/2604.00444v1).

## Source check qualifications

- The welfare statement is an expectation, not a guarantee for every realized matching.
- The comparator is the optimal advice-choice profile, not an omniscient planner.
