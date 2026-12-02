---
type: "source"
kind: "paper"
title: "Automated Researchers Can Mitigate Well-characterized Alignment Failures"
author: ["Chen, Yueh-Han","Wen, Jiaxin","Kirchner, Jan Hendrik"]
issued: "2026-08-28"
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.28945"
arxiv: "2608.28945"
accessed: 2026-10-15
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Automated alignment research and evaluation limits"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Automated Researchers Can Mitigate Well-Characterized Alignment Failures

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Work done during Anthropic Fellows Program; developer-run evaluation.

## Facts

- Human ideas span seven of ten failures; researchers could not iterate on submissions. Source text: "30 ideas from 28 human researchers" (§4, Human Ideas as Baselines and Seeds). source edition 2026-08-28; original documented statement; checked 2026-10-15. ^c2i-20261015-011-f1
- Mean search time6.4h; best-of-many selection over noisy evaluations biases comparison upward. Source text: "roughly 150 scored methods" (§5.1, human-baseline comparison). source edition 2026-08-28; original documented statement; checked 2026-10-15. ^c2i-20261015-011-f2

## Views

Authors favor automated search on measurable failures while humans design evaluations and refine methods. Evidence of narrow research execution, not matched researcher replacement or comprehensive alignment. ^c2i-20261015-011-v1

## Summary

Five parallel researchers, repeated feedback and one-shot human submissions are different budgets/opportunities. Human seeding’s null result does not remove human literature, benchmark design or oversight contributions. $4/hour inference excludes training, evaluation and engineering; it is not an all-in productivity comparison.

Capability gates detect significant degradation on three benchmarks; nonsignificance is not equivalence. Monitoring flags 39/1,601 trajectories, not a validated total cheating rate. Frontier-checkpoint experiment optimizes Petri itself: scores of 65% versus production 72% concern ten dimensions, not overall alignment. Unknown failures and post-training durability remain unresolved.

## Key numbers

- Mean search time6.4h; best-of-many selection over noisy evaluations biases comparison upward. (§5.1, human-baseline comparison).

## Methods and limits

Dot reading record: Read main article/selected appendix passages; remaining appendices/figures/code uninspected. Anthropic Fellows research; developer incentives and model-based evaluation.

Checked the two cited passages and relevant context, not every retained draft claim.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Do not label the human comparison as matched iterative researcher replacement.

The dot draft reported this broader reading scope: Read main article/selected appendix passages; remaining appendices/figures/code uninspected. Anthropic Fellows research; developer incentives and model-based evaluation.

## Versions and access

- https://alignment.anthropic.com/2026/automated-alignment-researchers/
