---
type: "source"
kind: "paper"
title: "Examining Social Attribution in LLM Reasoning: A Theory-Guided Probing Methodology"
author: ["Yu, Zhaoxin", "Kong, Qingchao", "Zeng, Dajun", "Mao, Wenji"]
issued: 2026-10-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.12022"
doi: "10.48550/arXiv.2610.12022"
arxiv: "2610.12022"
accessed: "2026-10-13"
tier: 2
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["Validity of AI behavioural and social evaluations"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Examining Social Attribution in LLM Reasoning: A Theory-Guided Probing Methodology

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read full main text and selected annotation, filtering, statistics and limitations appendices. Code and data not tested. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Developer preprint introducing a benchmark and interpretability method. Controls and caveats; novelty framing and theory-conditioned labels limit generalization.

## Facts

- After 1,161 disagreements, the benchmark retains 7,639 task/language questions. "two psychology experts" (4.1 and Appendix B.6). As of 2026-10-08; original. [Source checked](https://arxiv.org/html/2610.12022v1). ^f1
- Accuracy excludes invalid outputs; Grok-4.3 averages 58.00% agreement over tasks/prompts. "Invalid predictions are excluded" (4.1 metrics and 5.2 results). As of 2026-10-08; original. [Source checked](https://arxiv.org/html/2610.12022v1). ^f2

## Views

- Yu and colleagues find intention and obligation most consistently decodable and directionally influential. Moderate weight within five tested backbones and specific prompts. ^v1

- Dot reader assessment: selecting expert-agreed cases excludes contested judgments; preserving marginal distributions does not restore those disagreements. Neither benchmark agreement nor parameter-size association establishes fair adjudication. ^v2

## Summary

The study constructs a bilingual benchmark of responsibility and blame judgments from theory-based vignettes and reconstructed social narratives. Two psychology experts independently annotate each task and language variant. Removing 1,161 disagreements leaves 7,639 questions, creating a consistent evaluation reference while excluding contested cases. Translation does not expand the cultural origins of the underlying material, and the question count should not be interpreted as that many independent situations.

Model evaluation measures exact agreement with expert labels and relative rankings among agents. Grok-4.3 averages 58.00% exact agreement across tasks and prompting strategies. Invalid outputs are excluded from the general accuracy calculation, although this particular model has complete valid-output coverage. Thus its score reflects disagreement with the reference rather than missing answers. Size-related performance associations cannot isolate parameter count from model family and training differences.

The interpretability component probes five attribution dimensions and intervenes at the label-token prediction step. Matched random and shuffled controls strengthen evidence that some decoded directions influence outputs. They do not establish that the complete reasoning process matches human attribution theory or that a correct moral verdict has been recovered. The benchmark offers a defined comparative target, with explicit limitations useful for evaluating social reasoning. Expert agreement, decodability, intervention effects, and legitimate adjudication remain different claims. Preserving aggregate label distributions after filtering cannot restore excluded moral disagreement or establish population consensus.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- After 1,161 disagreements, the benchmark retains 7,639 task/language questions. (4.1 and Appendix B.6; see Facts).
- Accuracy excludes invalid outputs; Grok-4.3 averages 58.00% agreement over tasks/prompts. (4.1 metrics and 5.2 results; see Facts).

## Methods and limits

Expert-agreed labels, constrained cultural coverage and late-token probe interventions. Negative-outcome vignettes and reconstructed Reddit narratives omit context. Linear residualization cannot fully separate constructs; late-token edits need not reveal the complete reasoning process.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2610.12022v1); checked passages are linked individually in Facts.
- The named bibliographic helper was attempted for 2610.12022 and returned HTTP 429 from export.arxiv.org. Bibliography remains pending; no successful retraction check is claimed.

## Source check qualifications

- Grok has 100% valid outputs in Appendix E.3; exclusion rule does not lower its particular coverage.
- Questions include task/language variants, not 7,639 independent vignettes.
