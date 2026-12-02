---
type: source
kind: paper
title: "ResSafe: Learning Safety Filtering with Residual Reinforcement Learning for Humanoids"
author: ["Qu, Gechen", "Zhang, Tong", "Zhang, Bike", "Wang, Yen-Jen", "Sreenath, Koushil", "Tomlin, Claire", "Choi, Jason Jangho"]
issued: 2026-09-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.15988"
accessed: "2026-10-12"
tier: 2
arxiv: "2609.15988"
version-read: "v1"
license: "CC BY-NC-ND 4.0"
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification","Robot safety and harmful-action evaluation","Learned humanoid safety monitors and fallback validation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/ResSafe - Residual Balance Corrections and Transfer Boundaries.md"
csl-type: preprint
---

# ResSafe: Learning Safety Filtering with Residual Reinforcement Learning for Humanoids

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Tables 1/3 and limitations; hardware totals independently summed

**Who is behind it.** Berkeley/UCLA robotics authors; method proponents evaluate their own approach. The acknowledgments name NSF, DARPA and UCLA support.

## Facts

- Payload simulation falls were 7.29% for the nominal policy, 1.20% for the randomized baseline and 1.11% for ResSafe. "1.11%" (Table 1). As of 2026-09-14. Original source account. [Source](https://arxiv.org/html/2609.15988v1). ^f1
- Summing four ten-trial hardware motions gives falls of 3/40 ResSafe, 33/40 nominal, 9/40 randomized and 17/40 hyperplane. "Fall" (Table 3). As of 2026-09-14. Original source account. [Source](https://arxiv.org/html/2609.15988v1). ^f2

## Views

- The supplied draft attributes the following assessment to the named source authors: Gechen Qu and colleagues interpret residual learning as a form of minimum-intervention safety filtering. The draft separates that architectural analogy from a hard safety certificate and records missing exteroceptive protection. This attribution was not resampled in this pass. [Source](https://arxiv.org/html/2609.15988v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

Residual corrections reduce payload simulation falls from 7.29% nominal to 1.11%, versus 1.20% for payload-randomized training (Table 1: 1.11%). Nominal unloaded tracking is better than ResSafe, so improvement is not universal dominance. Hardware has four motions, ten trials each. Summing Table 3’s Fall counts gives 3/40 ResSafe, 33/40 nominal, 9/40 randomized baseline and 17/40 hyperplane filter. One motion favors randomized baseline, 0/10 versus 2/10. These are selected demonstrations, not population reliability. Simulated trade-off experiments use privileged information for both the actor and critic networks (Appendix B.1–B.2); deployment/generalization use a different student-policy setting. Those evidence streams are not interchangeable. Authors interpret residual learning as implicit minimum-intervention filtering. Useful architectural analogy, not certification. The draft analyst assesses that maximizing expected survival time need not maximize probability of surviving the entire horizon; the objectives require an additional equivalence argument. Hardware feasibility merits attention, while environmental collision protection is unestablished. Authors acknowledge a blind safety filter without exteroceptive perception (§7), limited training diversity and no hard safety guarantee. Berkeley/UCLA preprint, NSF/DARPA support.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- Quantitative values and their locations are recorded in the two Facts above; no additional draft numbers are asserted here.

## Methods and limits

- Only the identified source passages were sampled; no code, underlying data or independent replication was checked.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Simulation falls and four-motion hardware results match; no general safety guarantee.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2609.15988) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2609.15988, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
