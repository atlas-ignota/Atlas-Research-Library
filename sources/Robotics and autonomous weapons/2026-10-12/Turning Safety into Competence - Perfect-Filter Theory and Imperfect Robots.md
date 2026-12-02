---
type: source
kind: paper
title: "Turning Safety into Competence: Minimally Exploitable Robot Policies via Safety-Filtered Reinforcement Learning"
author: ["Wu, Ruihan", "Yang, Rui", "Oh, Donggeon David", "Nguyen, Duy", "Hu, Haimin"]
issued: 2026-09-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.27312"
accessed: "2026-10-12"
tier: 2
arxiv: "2609.27312"
version-read: "v1"
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Turning Safety into Competence - Perfect-Filter Theory and Imperfect Robots.md"
csl-type: preprint
---

# Turning Safety into Competence: Minimally Exploitable Robot Policies via Safety-Filtered Reinforcement Learning

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Theorem1 and simulation results §VI-A

**Who is behind it.** Named authors or publisher reporting the work described; the inspected passages provide the evidence. Additional affiliations and funding were not independently checked.

## Facts

- Theorem 1 assumes perfect filters and safe-strategy-restricted competitors. "perfect filters" (Theorem1). As of 2026-09-23. Original source account. [Source](https://arxiv.org/html/2609.27312v1). ^f1
- Simulated tournament results report 76.5% wins and 90.0% safe episodes; empirical exploitability uses the strongest finite-pool opponent. "strongest pool opponent" (§VI-A). As of 2026-09-23. Original source account. [Source](https://arxiv.org/html/2609.27312v1). ^f2

## Views

- The supplied draft attributes the following assessment to the named source authors: Ruihan Wu and colleagues favor training task behavior with the same safety filter that remains active at execution. The draft interprets the comparisons as evidence for controller/filter co-adaptation within a narrow setting. This attribution was not resampled in this pass. [Source](https://arxiv.org/html/2609.27312v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

Theorem 1 assumes perfect filters and competitors restricted to safe strategies (§IV). Its non-exploitability result does not establish guarantees for learned approximate filters against unrestricted adversaries. Symmetric simulation reports 76.5% wins and 90.0% safe episodes; exploitability uses the strongest pool opponent (§VI-A), not every possible opponent. Five training seeds; eight baseline variants. Hardware evaluates ten rounds in each attacker/defender role (§VI-B). Safety rates were 80% attacking and 90% defending; both achieved 70% task success. Tracking used external localization. These are small controlled trials, not deployment certification. Authors favor learning task behavior with the same filter retained during execution. Baselines given filters only after training improved safety without matching competitive performance. Useful evidence that controller/filter co-adaptation matters, but this does not resolve semantic hazards or open-world sensing. Approximation-error guarantees remain open (§VII). Johns Hopkins/Princeton robotics preprint; method authors evaluate their own approach. Moderate evidence for this narrow architecture, low evidence of general robot safety.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification. These distinctions matter when comparing the account with related research.

## Key numbers

- Quantitative values and their locations are recorded in the two Facts above; no additional draft numbers are asserted here.

## Methods and limits

- Only the identified source passages were sampled; no code, underlying data or independent replication was checked.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Restricted-game theorem and 76.5% wins/90% safety match; finite pool is not every adversary.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2609.27312) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2609.27312, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
