---
type: "source"
kind: "paper"
title: "On the computation of covert channel capacity"
author: ["Asarin, Eugene","Dima, Cătălin"]
issued: "2010-01"
publisher: "RAIRO - Theoretical Informatics and Applications"
link: "https://doi.org/10.1051/ita/2010004"
doi: "10.1051/ita/2010004"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert-channel capacity and assurance limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# On the computation of covert channel capacity

**Provenance.** DOI verified. [Publisher-deposited Numdam PDF](https://www.numdam.org/item/10.1051/ita/2010004.pdf); read introduction, definitions, §5.2 and conclusion, not all proofs.

**Who is behind it.** Asarin at Université Denis Diderot/CNRS; Dima at Université Paris-Est/Paris 12. Formal-methods research, not an evaluator's product experiment.

## Facts

- The model states "No probabilistic situations are modeled" (p.38); shared-clock synchronous transmission and no receiver feedback are assumed. Original model, 2010. ^f1
- For input-deterministic channels, capacity equals "the entropy of the output language" (Proposition 5.6, pp.56–57). Original theorem, 2010. ^f2

## Views

- The authors identify unrestricted computability as a conjecture rather than an established general algorithm (§6, p.57). ^v1

## Summary

Finite-state transducers encode distinguishable sender messages under nondeterminism. The paper separates finite-prefix and infinite-word capacity definitions, derives bounds using graph/spectral methods, and solves selected classes exactly. An infinite-word definition can conceal reception-delay problems (pp.38–39).

## Key numbers

No product rate or acceptance threshold.

## Methods and limits

Mathematical bounds per synchronous step, not automatically bits/second. No probabilistic noise, feedback, or adversarial scheduling game.
