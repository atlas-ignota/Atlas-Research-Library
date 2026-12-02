---
type: "source"
kind: "paper"
title: "A Principled Approach to Randomized Selection under Uncertainty: Applications to Peer Review and Grant Funding"
author: ["Goldberg, Alexander", "Fanti, Giulia", "Shah, Nihar B."]
issued: 2025-06-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.19083"
doi: "10.48550/arXiv.2506.19083"
arxiv: "2506.19083"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["The field"]
topics: ["Metascience and research funding experiments"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# A Principled Approach to Randomized Selection under Uncertainty: Applications to Peer Review and Grant Funding

## Provenance
Imported from `inbox/dot 2026-10-12/MERIT Randomized Selection - Robust Ranking Is Not Measured Grant Impact.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: arXiv v3 metadata and primary HTML §3 utility/validity plus §4.3–4.4 postprocessing theorem/algorithm context.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read v3 main motivation, formulation, algorithm descriptions, axioms, experiments and limitations; detailed proofs, full pseudocode and implementation not audited. Carnegie Mellon researchers' preprint; no venue established here. Runtime feasibility is distinct from actual grantmaking effectiveness. Section 3's sentence saying to choose n proposals conflicts with its k-selection formulation and appears a prose typo.

CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. This attributed summary and commentary adapt the paper without implying endorsement.

- Bibliographic/edition checks: Set canonical read-version link/arxiv to v3 explicitly, revised 2025-10-22; first submitted 2025-06-23. Authors match; bib: pending.

## Facts
- Objective maximizes the worst-case expected count of true top-k proposals selected, ranked by their quality (§3), over rankings compatible with quality intervals. Intervals supply a partial ordering; this is not maximization of cardinal social impact or expected lives improved. Exact excerpt checked: "ranked by their quality" (§3 Ex ante optimality and). [Read source](https://arxiv.org/html/2506.19083v3). Source edition dated 2025-10-22; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Ex-post validity requires that an interval-dominated candidate cannot be chosen without its dominator (§3, must also be selected). A post-processing step enforces this alongside the worst-case objective. Exact excerpt checked: "must also be selected" (§3 Ex post validity; §4.3–4.4 and). [Read source](https://arxiv.org/html/2506.19083v3). Source edition dated 2025-10-22; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors argue principled randomization can improve robustness when probability models are untrustworthy. Strong as an explicitly defined optimization proposal; uncertain as institutional guidance without credible intervals, a justified objective and prospective outcome evaluation. The method does not establish that every ambiguous grant decision should be randomized. ^v1

They also show a deterministic optimum exists under a fully specified Bayesian model and expected-utility objective. That is a mathematical distinction between decision criteria, not evidence that real funders possess such models. Expected-performance similarity in the simulated model is not a general no-regret guarantee. ^v2

## Summary
MERIT optimizes robust selection under interval uncertainty and a top-k objective. Institutional use needs justified quality intervals, budgets, and prospective impact evidence.

Objective maximizes the worst-case expected count of true top-k proposals selected, ranked by their quality (§3), over rankings compatible with quality intervals. Intervals supply a partial ordering; this is not maximization of cardinal social impact or expected lives improved. Ex-post validity requires that an interval-dominated candidate cannot be chosen without its dominator (§3, must also be selected). A post-processing step enforces this alongside the worst-case objective.

Authors argue principled randomization can improve robustness when probability models are untrustworthy. Strong as an explicitly defined optimization proposal; uncertain as institutional guidance without credible intervals, a justified objective and prospective outcome evaluation. The method does not establish that every ambiguous grant decision should be randomized.

They also show a deterministic optimum exists under a fully specified Bayesian model and expected-utility objective. That is a mathematical distinction between decision criteria, not evidence that real funders possess such models. Expected-performance similarity in the simulated model is not a general no-regret guarantee.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records.

## Key numbers
- Objective maximizes the worst-case expected count of true top-k proposals selected, ranked by their quality (§3), over rankings compatible with quality intervals. Intervals supply a partial ordering; this is not maximization of cardinal social impact or expected lives improved. (Checked fact f1.)
- Ex-post validity requires that an interval-dominated candidate cannot be chosen without its dominator (§3, must also be selected). A post-processing step enforces this alongside the worst-case objective. (Checked fact f2.)

## Methods and limits
- Importer reading: arXiv v3 metadata and primary HTML §3 utility/validity plus §4.3–4.4 postprocessing theorem/algorithm context.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** All randomized methods compared, including MERIT, violate monotonicity in budget (§5.2). Increasing the number of awards can reduce a particular candidate's selection probability. The proposed monotone variant trades away ex-ante optimality. ^f3
- **Dot draft; not sampled in this import.** Evaluations use 50 synthetic samples under a linear reviewer-error model and simulate decisions on Swiss NSF, NeurIPS and ICLR reviews (§6.1). Ground-truth real-world research impact is not observed; worst-case success uses the same interval objective the algorithm optimizes. ^f4
- **Dot draft; not sampled in this import.** Model assumes that all proposals request the same budget (§8). Unequal indivisible grant costs are not solved by the present algorithm. ^f5

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

An AI-safety funder would first need to defend a common quality ordering. Selecting more top-ranked projects can diverge sharply from maximizing a heavy-tailed portfolio's impact, and interval overlap is not itself proof that two projects have equal merit. Unmodeled complementarities, downside risks, heterogeneous costs and mentor constraints matter. Useful for designing a transparent pilot; no deployment is recommended from this paper alone.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2506.19083) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2506.19083\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Goldberg, Alexander","Fanti, Giulia","Shah, Nihar B."]. Previous issued: "2025-06-23". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
