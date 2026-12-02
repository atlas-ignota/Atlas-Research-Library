---
type: source
kind: paper
title: "Evaluate the Stack, Not the Layer: Do Deterministic and LLM Gates for Agent Actions Fail Independently?"
author: ["Yang, Chenglin"]
issued: 2026-10-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.07359"
arxiv: "2610.07359"
accessed: 2026-10-13
license: "arXiv.org perpetual non-exclusive license"
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI monitor calibration and adversarial evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Evaluate the Stack — agent action gates and correlated misses

**Provenance.** Read [v1](https://arxiv.org/html/2610.07359v1), §§I–V, provenance caveats and Appendix A. Bibliography verified with the supplied helper.

**Who is behind it.** Chenglin Yang, University of Lancashire; evaluates a particular runtime's rules and authored corpora. No independent production audit or adaptive attacker.

## Facts

- On 560 block-labelled cases, one rule–judge pair jointly missed "7 of 560" (1.3%); one judge–judge pair missed "29 of 560" (5.2%) (§I). October 2026; original PRIMARY-definition measurements, crediting human escalation as caught. ^f1
- The corpus contains 1,119 actions: 560 block, 379 allow, 180 warn (Table I). Quote: "1,119". October 2026; original constructed dataset; warn cases excluded from miss/FPR denominators. ^f2
- Escalation verdict "review" changes miss accounting, but the study has "no data on such a layer" (§II-F), referring to downstream humans. October 2026; original methodological disclosure. ^f3

## Views

- Yang argues joint errors must be measured; individual accuracy and vendor diversity do not establish independent protection. ^v1

## Methods and limits

Partly rule-tuned corpora; one archived judge lacks version provenance; served-model substitutions affect another. Selected results above do not quantify human review or stopping reliability.
