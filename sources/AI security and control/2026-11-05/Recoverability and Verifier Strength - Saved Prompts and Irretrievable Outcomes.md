---
type: source
kind: paper
title: "Recoverability and Verifier Strength: Two Measured Preconditions for Unattended Agent Self-Improvement"
author:
  - Wang, De
  - Qi, Peng
issued: 2026-10-20
publisher: arXiv
link: http://arxiv.org/abs/2610.27465
arxiv: "2610.27465"
accessed: 2026-11-05
license: CC BY 4.0
tier: 2
areas:
  - AI security and control
topics: ["Application recovery, backup access and failure recurrence"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Recoverability and Verifier Strength: Two Measured Preconditions for Unattended Agent Self-Improvement

## Provenance

Preprint supplied by dot escher. Read definitions, controlled experiment 5.2 and Appendix C, with selected limitations; no platform artifacts were executed.

## Who is behind it

De Wang and Peng Qi list Uniphore affiliations and evaluate their own platform/acceptance approach. The acknowledgments credit executive sponsorship. Controlled tests concern prompt revisions in tau-squared-bench; their product position and proposed autonomy rule should be distinguished from independent assurance.

## Versions and related records

- Read source: https://arxiv.org/html/2610.27465v1 (2610.27465v1, 2026-10-20).
- arXiv record: https://arxiv.org/abs/2610.27465.

## Facts

- Saved-prompt restoration matches the unchanged-agent noise floor: fidelity 0.95 across twenty test tasks, difference CI [-0.038,0.038], equivalence margin ±0.05 (Appendix C). Quote: "restored prompt is identical". This establishes bounded equivalence, not deterministic identity of every outcome. As of 2026-10-20 preprint. Original platform experiments in a benchmark environment. ^f1
- Three regenerated undos score fidelity 0.75/0.83/0.90 on thirty training tasks, versus floor 0.98. "the gate refused all three undos" (Appendix C); these are counterfactual installations, not admitted production reversions, and use different support from saved-copy testing. As of 2026-10-20 preprint. Original platform experiments in a benchmark environment. ^f2
- Three admitted edits change outcomes on fifty airline tasks by 0.17 beyond a 0.08 noise floor; one fourth edit's runs were lost (Appendix C). The metric counts outcomes that "changed" (§2), including improvements, not only harm or irreversible real-world transactions. As of 2026-10-20 preprint. Original platform experiments in a benchmark environment. ^f3

## Views

- Wang and Qi propose permitting unattended changes only where a stored version can be restored and verifier strength is measured (Conclusion; §3). Their proposed rule is a recommendation, while the verifier-strength/regret trend remains statistically unresolved in the reported experiment. ^v1

## Summary

The paper proposes recoverability and verifier strength as preconditions for unattended agent self-improvement, then tests aspects of that proposal with a platform case study and controlled prompt-edit experiments. The airline evaluation has 50 tasks split into 30 training and 20 test tasks. A reference verifier scores stored trajectories, allowing alternative verifiers to be compared without rerunning all agents.

Recoverability is assessed against stochastic noise floors. Restoring a saved prompt produces fidelity 0.95 on the test tasks, with the difference from the unchanged-agent floor bounded by an equivalence interval of [-0.038, 0.038] within a ±0.05 margin. Three regenerated undos achieve 0.75, 0.83 and 0.90 on the training tasks against a 0.98 floor. The gate rejected all three, so these runs show what installation would have done rather than failures admitted into production.

Three accepted edits with complete data also changed benchmark outcomes beyond a null-change floor. Changes went in both directions; the metric measures changed outcomes, not harm alone or observed irreversible real-world transactions. Another admitted edit had lost runs. Meanwhile, the hypothesized slope relating weaker verification to worse candidate selection is not statistically resolved. The evidence supports narrow distinctions about stored configuration and delivered outcomes; it does not validate an unattended-safety guarantee for weight, tool or skill changes.

## Key numbers

- Saved-prompt fidelity 0.95; difference CI [-0.038, 0.038], equivalence margin ±0.05 (Appendix C).
- Regenerated undos: 0.75 / 0.83 / 0.90 on 30 training tasks, floor 0.98 (Appendix C).
- Three edits on 50 tasks: outcome-change reach exceeds a 0.08 floor by 0.17; fourth edit missing runs (Appendix C).

## Methods and limits

Saved-copy and regenerated-undo tests use different task support. All three regenerated undos were rejected. Prompt edits, stochastic benchmark tasks and ordinary failures do not establish safe adversarial self-modification. The regret slope includes zero; proposed autonomy policy is not an experimentally validated universal rule.
