---
type: source
kind: paper
title: Precise Verification of Transformers through ReLU-Catalyzed Abstraction Refinement
author:
  - Liu, Hengjie
  - Zhang, Zhenya
  - Zhao, Jianjun
issued: 2026-05-14
publisher: arXiv
link: http://arxiv.org/abs/2605.14294
doi: 10.1007/978-3-032-32526-6_25
arxiv: "2605.14294"
accessed: 2026-11-05
license: CC BY 4.0
tier: 2
areas:
  - AI security and control
topics: ["Guaranteed-safe AI proposals"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Precise Verification of Transformers through ReLU-Catalyzed Abstraction Refinement

## Provenance

CAV-related preprint supplied by dot escher; checked experimental setup, evaluation text and original HTML Table 2. Bibliographic lookups for both the arXiv preprint and Springer chapter identify the same work; the read edition is the preprint.

## Who is behind it

Hengjie Liu, Zhenya Zhang and Jianjun Zhao are affiliated with Kyushu University; Zhang also lists the National Institute of Informatics. The paper states JST/JSPS support and no relevant competing interests. Its empirical evaluation is performed by the method's authors; artifacts were not independently run.

## Versions and related records

- Read source: https://arxiv.org/html/2605.14294v1 (2605.14294v1, 2026-05-14).
- DOI: https://doi.org/10.1007/978-3-032-32526-6_25.
- arXiv record: https://arxiv.org/abs/2605.14294.

## Facts

- Evaluation uses ten sentiment classifiers, 140 tasks each, with "single-word perturbations" in L1 embedding space (§5.1). These certificates preserve predicted class, not generative language behavior or semantic substitutions. As of 2026-05-14 preprint. Original author evaluation. ^f1
- Deepest standard model has six encoder layers, eight heads and hidden size 512; models use "normalization without variance calculation" (§5.1/Table1). Four-layer TinyBERT is also tested. Parameter counts unreported. As of 2026-05-14 preprint. Original author evaluation. ^f2
- Six-layer SST average radius-search time is 973.50 seconds for optimization-based BuFFeT versus 11.38 for baseline; Yelp 673.42 versus 8.05 (Table2). Comparison concerns "time costs", not a service-level latency guarantee. As of 2026-05-14 preprint. Original author evaluation. ^f3
- Approximation-based certification can "throw false alarms" (§5.1). Failure to certify is not proof of an adversarial example; binary search finds verifier-certifiable radius, not necessarily true maximal robustness. As of 2026-05-14 preprint. Original author evaluation. ^f4

## Views

- Liu and colleagues argue that refinement yields larger certifiable perturbation radii, especially in deeper tested encoders (§5.2). This is a claim about the verifier's precision on local robustness tasks, without a quantified claim of general model safety. ^v1

## Summary

BuFFeT improves transformer robustness verification by refining abstractions for nonlinear attention computations using ReLU-based representations. Its rule-based and optimization-based variants seek tighter bounds than the CrownBaF baseline. The relevant outcome is the largest radius the verifier can certify while preserving a classification decision, rather than measured safe behavior in arbitrary language tasks.

The evaluation uses 1,400 single-word embedding-space perturbation tasks across ten sentiment classifiers. Standard encoders range up to six layers, with eight attention heads and hidden size 512; TinyBERT provides an additional compact-model case. The optimization-based variant can enlarge certificates, but doing so is expensive. Original HTML Table 2 puts the six-layer SST search at 973.50 seconds versus the baseline's 11.38 seconds, and the Yelp counterpart at 673.42 versus 8.05 seconds. Row groups and column labels were checked in the original table.

The authors explicitly acknowledge that approximation can fail to certify a robust example. Consequently, failure to produce a certificate is not evidence of an actual adversarial input, and a larger certified radius is not a detection or deployment-success rate. The work supports a bounded local-verification capability on the tested encoders; it does not establish frontier-scale generative-model assurance.

## Key numbers

- Ten classifiers × 140 tasks = 1,400 verification tasks (§5.1).
- Six-layer SST: 973.50 s optimization-based versus 11.38 s baseline; six-layer Yelp: 673.42 s versus 8.05 s (Table 2; original cells/spans checked).

## Methods and limits

Checked methods, relevant evaluation passages and Table 2; no artifact execution or visual plot-value extraction. Normalization omits variance calculation. Inputs are embedding perturbations, not a validated set of meaningful word substitutions. Reported certificate gains are not verified-success percentages.
