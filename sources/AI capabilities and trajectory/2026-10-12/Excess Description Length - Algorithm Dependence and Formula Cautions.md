---
type: "source"
kind: "paper"
title: "Excess Description Length of Learning Generalizable Predictors"
author: ["Donoway, Elizabeth", "Joren, Hailey", "Roger, Fabien", "Leike, Jan"]
issued: 2026-01-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.04728"
doi: "10.48550/arXiv.2601.04728"
arxiv: "2601.04728"
accessed: 2026-10-15
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Post-training scaling and capability elicitation","Benchmark integrity, grading and contamination"]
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

# Excess Description Length of Learning Generalizable Predictors

## Provenance
Imported from `inbox/dot 2026-10-12/Excess Description Length - Algorithm Dependence and Formula Cautions.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Primary arXiv v1 §§3.2,4.1,4.5 and abstract metadata.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Berkeley/Anthropic theoretical preprint. Definitions, main bounds, limitations and selected appendix proofs read; page 6 visually checked against the PDF. Not a complete proof audit or empirical replication.

- Bibliographic/edition checks: Author/date metadata matches; f2 must say theorem sufficient conditions and expectation, not per-run guarantee.

## Facts
- EDL subtracts final held-out loss times sample count from first-exposure sequential coding cost (§3.2, Eq.7). Its dependence on the optimizer means it is not an intrinsic property of model class and data alone (§4.5). Exact excerpt checked: "not an intrinsic property" (§4.5 line365;§3.2 Eq7 line173). [Read source](https://arxiv.org/html/2601.04728v1). Source edition dated 2026-01-08; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Theorem 4.2 supplies sufficient conditions for non-negativity in expectation: a population-monotonic learning algorithm, i.i.d. training data, and an independent same-distribution test sample. It does not guarantee non-negativity for each finite realization or establish that population monotonicity is necessary. Exact excerpt checked: "population-monotonic algorithm" (Theorem4.2,§4.1 lines245–267). [Read source](https://arxiv.org/html/2601.04728v1). Source edition dated 2026-01-08; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors present EDL as a diagnostic of elicitation versus teaching. Useful conceptual distinction; operational validation and formula checking are necessary before quantitative reliance. ^v1

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Authors acknowledge EDL is not a semantic measure of knowledge (§7.2). ^f3

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

**Analyst correction.** Printed Eq.20 divides EDL minus SDL by n but retains an extra n on the right. Eq.43 gives the consistent unnormalized identity; dividing that identity removes the extra factor. Eq.19 also visibly contains an erroneous equality to n. The appendix supports normalized convergence under consistency, not necessarily convergence of the absolute gap to zero. Do not copy these formulas uncritically.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2601.04728) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Full-text upkeep — 2026-10-14

Original arXiv article page identifies only arXiv's nonexclusive distribution license, not permission for third-party full-text copying; leave wanted.

Checked route: [https://arxiv.org/abs/2601.04728v1](https://arxiv.org/abs/2601.04728v1). The library does not contain a new complete reproduction from this pass.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): extended reading

**Provenance.** Main text, physical PDF pp1-14, plus selected main-result proofs pp15-16; not a complete proof audit. Companion empirical paper not read. No explicit document-wide prohibition or confidentiality notice located in read text; abstract record's nonexclusive arXiv licence is already recorded separately in source note.

### Additional checked passages

- "not an intrinsic property" (§4.5, physical p7). Original source; checked 15 October 2026. ^c2ft-20261015-summary-0-f1
- "not a semantic measure of knowledge or understanding" (§7.2, physical p13). Original source; checked 15 October 2026. ^c2ft-20261015-summary-0-f2

## Summary

The authors propose excess description length (EDL) as an operational way to study whether supervised fine-tuning mostly exposes an existing capability or encodes new predictive structure. EDL subtracts n times the final model's held-out loss from the sequential codelength incurred when training examples are first encountered. Unlike surplus description length, this reference uses achieved test loss rather than an unknown optimal loss, making the proposed quantity computable from training logs and a test set. It depends on initialization, example order and the training algorithm, including its stopping rule.

The paper supplies conditional theoretical results and simplified toy settings rather than a new standalone empirical benchmark. Its non-negativity result is in expectation for population-monotonic learning with independent same-distribution train and test samples; it does not guarantee a non-negative estimate in every finite run. Toy examples discuss random labels, coverage of distinct concepts, and fast format learning that can obscure a capability signal. The authors recommend controlling the algorithm, specifying scored output tokens, and reporting measurement variability. They explicitly distinguish predictive compression from semantic knowledge or understanding.

The main-text asymptotic formulas contain inconsistencies already flagged in this source note. The unnormalized identity in Appendix A, Eq 43, yields (EDL-SDL)/n = L* - Ltest; its normalized gap can vanish under the stated consistency conditions without establishing that the absolute gap vanishes. Quantitative use therefore requires checking definitions and formulas rather than treating the headline interpretations as established diagnostics of latent capability.

## Key numbers

- EDL = MDL - n × Ltest(final model); the per-example normalization is EDL/n. (§3.2 Eq 7 and §3.4, physical pp 4-5).
- Expected EDL is at least zero under the stated i.i.d., independent-test and population-monotonicity conditions. (§4.1 Theorem 4.2, physical p 5; finite-realization caveat p 6).
- The authors preview roughly 0.01-0.1 bits per trainable parameter for elicitation versus above 1 bit per parameter for teaching. These are their report of companion-paper observations, not new experiments independently examined here. (§6.4 p 12 and §7.1.1 p 13).

## Methods and limits

- Formal definitions, conditional theorems, selected proofs and analytically tractable toy models; no independent replication or complete proof review in this pass.
- Algorithm, data ordering, final stopping point, held-out distribution, token selection and finite-test noise affect the estimate. The paper is about supervised fine-tuning; extensions to RL and preference optimization remain future work (§7.2).
- Toy models isolate mechanisms and do not establish a validated decision rule for realistic neural-network learning. Predictive compression does not reveal representations or semantic understanding (§6.3, §7.2).
- Treat main-text Eq 19-20 and their appendix restatement cautiously; Eq 43 gives the coherent unnormalized algebra. The normalized convergence statement is weaker than absolute convergence.
