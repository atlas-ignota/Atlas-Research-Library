---
type: "source"
kind: "paper"
title: "Agents Are Systems, Not Models: Rethinking Agentic Evaluation"
author: ["Wiedmann, Luis", "Girrbach, Leander", "Schmid, Cordelia", "Akata, Zeynep"]
issued: 2026-10-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.01618"
doi: "10.48550/arXiv.2610.01618"
arxiv: "2610.01618"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark integrity, grading and contamination"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Agents are systems, not models: Rethinking agentic evaluation

## Provenance
Imported from `inbox/dot 2026-10-12/Agents Are Systems Not Models - Configuration and Verification Effects.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: ArXiv metadata, §4.1 outcomes/design and Appendix trajectory counts/hurdle definitions.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** CC BY 4.0 preprint. Main empirical design, results and limitations plus Appendix A.3–A.10 methodology/tables read; implementation not executed. University/Inria/Helmholtz authors; ERC, Krupp Foundation and public compute support acknowledged. Strong controlled comparisons within a narrow task setting, not independent replication. Authors disclose extensive AI assistance with human checking.

- Bibliographic/edition checks: ArXiv landing title uses Agents Are Systems, Not Models: Rethinking Agentic Evaluation; retain bib: pending.

## Facts
- Main design varies five axes across 432 configurations, repeating each five times on four specialist-model workflows (§4.1): 8,640 main runs. The over-18,000 headline includes additional experiments, not 18,000 independent tasks. Exact excerpt checked: "432 configurations" (§4.1, HTML line 148; Appendix Table 4 lines 307–316). [Read source](https://arxiv.org/html/2610.01618v1). Source edition dated 2026-10-01; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- runs that do not complete receive no score (§4.1). Completion is therefore a separate outcome, not silently equivalent to a zero in reported score means. Exact excerpt checked: "runs that do not complete receive no score" (§4.1, HTML line 146; Appendix hurdle methods line 376). [Read source](https://arxiv.org/html/2610.01618v1). Source edition dated 2026-10-01; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors recommend evaluating the configured system, including information, budget and verification affordances. The factorial design and repeated runs support this strongly for the included workflows. Their broader claim that systems change behavior more effectively than prompting rests on the verification dimension and an unusually powerful oracle. ^v1

## Summary
The configured system is the relevant evaluation unit. Information, budget, and verification can change outcomes substantially, while completion-conditioned scoring and powerful oracles limit deployment interpretation.

Main design varies five axes across 432 configurations, repeating each five times on four specialist-model workflows (§4.1): 8,640 main runs. The over-18,000 headline includes additional experiments, not 18,000 independent tasks. runs that do not complete receive no score (§4.1). Completion is therefore a separate outcome, not silently equivalent to a zero in reported score means.

Authors recommend evaluating the configured system, including information, budget and verification affordances. The factorial design and repeated runs support this strongly for the included workflows. Their broader claim that systems change behavior more effectively than prompting rests on the verification dimension and an unusually powerful oracle.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- Main design varies five axes across 432 configurations, repeating each five times on four specialist-model workflows (§4.1): 8,640 main runs. The over-18,000 headline includes additional experiments, not 18,000 independent tasks. (Checked fact f1.)
- runs that do not complete receive no score (§4.1). Completion is therefore a separate outcome, not silently equivalent to a zero in reported score means. (Checked fact f2.)

## Methods and limits
- Importer reading: ArXiv metadata, §4.1 outcomes/design and Appendix trajectory counts/hurdle definitions.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Appendix A.3 reports a pooled 46.1% between-configuration variance share among hurdle-clearing runs on three tasks, using task means removed (Table 8). The complementary roughly 54% is conditional run variability, not a universal agent failure rate. ^f3
- **Dot draft; not sampled in this import.** Information ranks first in the main Qwen experiments, but Budget rises from third to first rank for Sonnet 5 (§4.3; Table 16). The preferred intervention changes with model family. ^f4
- **Dot draft; not sampled in this import.** An oracle that scores submissions against reference solutions improves results while increasing runtime and cost (§4.3; Table 12). Authors call it the strongest form of system-level verification; weaker practical validators are not tested as equivalent. ^f5
- **Dot draft; not sampled in this import.** Costs for self-hosted open-weight models use first-party API list prices rather than measured hosting expenditure (Appendix A.7). Cached billed cost and uncached calculated cost differ for the closed model. ^f6

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

Four tasks in two domains are a narrow basis for general scientific-autonomy conclusions. The behavioral taxonomy is model-judged and clustered; score-based evidence and inferred behavioral explanations should not receive identical weight. Outcome selection can distort comparisons; authors examine matched completing configurations and medians, but these checks do not create a representative task sample.

When commissioning evaluations, require completion denominators, repeat runs, configuration disclosure, actual versus imputed cost, and a description of what the verifier truly knows. More time is not uniformly beneficial, and a reference-answer oracle is not a deployable truth guarantee.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2610.01618) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

