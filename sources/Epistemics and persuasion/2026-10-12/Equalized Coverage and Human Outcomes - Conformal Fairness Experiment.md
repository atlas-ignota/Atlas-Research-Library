---
type: "source"
kind: "paper"
title: "Conformal Prediction Sets Can Cause Disparate Impact"
author: ["Cresswell, Jesse C.", "Kumar, Bhargava", "Sui, Yi", "Belbahri, Mouloud"]
issued: 2024-10-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2410.01888"
arxiv: "2410.01888"
accessed: 2026-10-15
tier: 1
areas: ["Epistemics and persuasion","AI policy and governance"]
topics: ["Explanations and calibrated reliance on AI advice"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
license: "arXiv.org nonexclusive distribution licence (current abstract record)"
---

# Conformal Prediction Sets Can Cause Disparate Impact

## Provenance
Imported from `inbox/dot 2026-10-12/Equalized Coverage and Human Outcomes - Conformal Fairness Experiment.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Primary arXiv v2 §§2.4,5.2 and abstract metadata.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read main methods, results, limitations and ethics; appendices/code unaudited. Peer-reviewed Layer 6 AI/TD Securities study favoring outcome-based evaluation. Institutional ethics procedures, no internal IRB. Classification experiments are not actual employment or medical decisions.

- Bibliographic/edition checks: Title/date/authors match arXiv v2; comments identify ICLR2025 Spotlight. f1 recruited wording correction recommended.

## Facts
- 600 participants were recruited for three tasks and four arms (§5.2), with fifty scored trials each and immediate answer feedback. Protected-group labels describe stimuli, not participant groups. Exact excerpt checked: "600 participants" (§5.2, HTML lines216–219). [Read source](https://arxiv.org/html/2410.01888v2). Source edition dated 2025-02-13; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Fairness is operationalized through differences in accuracy gains versus control (§2.4: change in per-group accuracy), not a universal ethical or legal definition. Exact excerpt checked: "change in per-group accuracy" (§2.4, HTML lines124–130, Equations6–7). [Read source](https://arxiv.org/html/2410.01888v2). Source edition dated 2025-02-13; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors recommend equalizing set sizes or singleton frequency. Evidence supports testing downstream outcomes rather than assuming equal coverage ensures equal benefit. Correlation with set size does not isolate mediation or prove this replacement criterion universally fair. Generalization beyond these tasks and selected group definitions remains open. ^v1

## Summary
Equal statistical coverage need not yield equal improvements in people's decisions. The experiment's group definitions and outcome metric qualify broader fairness interpretations.

600 participants were recruited for three tasks and four arms (§5.2), with fifty scored trials each and immediate answer feedback. Protected-group labels describe stimuli, not participant groups. Fairness is operationalized through differences in accuracy gains versus control (§2.4: change in per-group accuracy), not a universal ethical or legal definition.

Authors recommend equalizing set sizes or singleton frequency. Evidence supports testing downstream outcomes rather than assuming equal coverage ensures equal benefit. Correlation with set size does not isolate mediation or prove this replacement criterion universally fair. Generalization beyond these tasks and selected group definitions remains open.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- 600 participants were recruited for three tasks and four arms (§5.2), with fifty scored trials each and immediate answer feedback. Protected-group labels describe stimuli, not participant groups. (Checked fact f1.)
- Fairness is operationalized through differences in accuracy gains versus control (§2.4: change in per-group accuracy), not a universal ethical or legal definition. (Checked fact f2.)

## Methods and limits
- Importer reading: Primary arXiv v2 §§2.4,5.2 and abstract metadata.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Analysis uses Generalized Estimating Equations for within-person dependence (§4.2). Table 2's maximum odds-ratio ratios are descriptive; individual treatment-effect stars do not establish significant differences between those ratios. ^f3
- **Dot draft; not sampled in this import.** Authors report that some estimates lacked 5% significance (§7); older/unknown FACET groups' harm estimates are not statistically established in Table 2. ^f4

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2410.01888) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/pdf/2410.01888v2](https://arxiv.org/pdf/2410.01888v2). The library does not contain a new complete reproduction from this pass.

