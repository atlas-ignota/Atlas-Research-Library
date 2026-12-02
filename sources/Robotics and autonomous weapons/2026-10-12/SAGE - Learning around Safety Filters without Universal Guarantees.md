---
type: source
kind: paper
title: "SAGE: Safety-Aligned Gradient Enforcement for Human--Robot Collaboration"
author: ["Li, Yisen", "Zhang, Hao", "Geng, Ruize", "Tseng, Yves", "Zhao, Ding", "Tseng, H. Eric"]
issued: 2026-09-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.21130"
accessed: "2026-10-12"
tier: 2
arxiv: "2609.21130"
version-read: "v1"
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/SAGE - Learning around Safety Filters without Universal Guarantees.md"
csl-type: preprint
---

# SAGE: Safety-Aligned Gradient Enforcement for Human–Robot Collaboration

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Abstract, Table I, §III-B/IV-B

**Who is behind it.** Named authors or publisher reporting the work described; the inspected passages provide the evidence. Additional affiliations and funding were not independently checked.

## Facts

- Across nine simulation scenarios SAGE reports 71.0% success and 0.5 collision steps per thousand environment steps. "collision steps per thousand environment steps" (Abstract and §IV-B). As of 2026-09-17. Original source account. [Source](https://arxiv.org/html/2609.21130v1). ^f1
- Constraint satisfaction is conditional on a nonempty feasible set; predictor-error bounds are needed for invariance. "conditional on this feasibility condition" (§III-B). As of 2026-09-17. Original source account. [Source](https://arxiv.org/html/2609.21130v1). ^f2

## Views

- The supplied draft attributes the following assessment to the named source authors: Yisen Li and colleagues favor combining auditable decision trees, an execution filter and training corrections for the mismatch between proposed and filtered actions. The draft regards the evidence as narrow and does not collapse payload drops and collisions into one safety result. This attribution was not resampled in this pass. [Source](https://arxiv.org/html/2609.21130v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

Nine simulated transport scenarios yield 71.0% success and 0.5 collision steps per thousand environment steps (§IV-B). This is not a per-episode accident probability. Plain filtering reduces collisions but lowers success from 67.3% to 59.3%; SAGE recovers performance. Guarantees are conditional on this feasibility condition (§III-B): a nonempty constrained action set, conservative predictor bounds, and bounded model error for invariance. Exact optimization does not mean exact dynamics. Hardware uses two Unitree G1 robots and a human partner (§IV-D), with four trials per formation described. This supports feasibility, not broad reliability certification. Authors combine auditable decision trees, a retained execution filter, and training-only corrections for proposal/filter mismatch and multi-actor updates. Moderate narrow experimental support. Lower collision frequency coexists with 20.8% payload drops, above the unshielded baseline’s 16.0% (Table I); safety metrics cannot be collapsed into one success claim. Tree-trace association with route progress is not demonstrated human comprehension. UT Arlington/Carnegie Mellon preprint; proponents test their own architecture. No global optimization convergence established.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- Quantitative values and their locations are recorded in the two Facts above; no additional draft numbers are asserted here.

## Methods and limits

- Only the identified source passages were sampled; no code, underlying data or independent replication was checked.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Rates and feasibility conditions match; collision-step frequency is not an episode probability.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2609.21130) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2609.21130, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
