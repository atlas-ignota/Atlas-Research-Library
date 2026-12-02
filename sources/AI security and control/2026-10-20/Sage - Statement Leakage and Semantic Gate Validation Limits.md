---
type: "source"
kind: "paper"
title: "Sage: Formalization with Semantic Correction"
author: ["Hirtz, Thomas","Jafarrahmani, Farzad","Sagueni, Abdelmouksit","Zhou, Xiang","Deng, Wenping","Zhang, Liang"]
issued: "2026-09-16"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.35790"
arxiv: "2609.35790"
accessed: "2026-10-20"
tier: 2
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Sage: Formalization with Semantic Correction

**Provenance.** Imported from dot escher's Sage - Statement Leakage and Semantic Gate Validation Limits.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** Huawei Lagrange Mathematics Computing Research Center, Paris. The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Reported answer leakage is witness/answer injection into statement translation, not evidence of training-data contamination. Table 6 leakage 2.7% Sage vs 70.9% monolithic dual-feedback matches prose in§6.3. Exact excerpt: "An LLM auditor detects injection of target witnesses or answers into proofless signatures." (§5.1 Evaluation Metrics). As reported in the edition dated 2026-09-30; Original experiment/report by these authors, not independent replication. ^f1
- Adversarial, stratified human audit:threeLeanannotators, 71.1% gate/majorityagreement. External labeled benchmark accuracies 85.7% and 88.8% are different populations; do not convert selected audit into prevalence estimate. Exact excerpt: "45 drafts oversampling silent semantic flaws" (§6 Semantic Gate Validation). As reported in the edition dated 2026-09-30; Original experiment/report by these authors, not independent replication. ^f2
- 300 OmniMATH proofless statements:Sage 94.7% compile, 50.3% jointcompilation+externalsemanticjudge atoneattempt. Statement proof placeholders; not certified theorem proofs. Exact excerpt: "50.3" (§6.3 Table5, Sage row, Compile-and-GoedelSM/pass@1; corroborated §1 prose). As reported in the edition dated 2026-09-30; Original experiment/report by these authors, not independent replication. ^f3

## Views

- Authors argue decomposed translation with compiler and semantic correction reduces silent semantic flaws; independent automated judge is still fallible. Author claims about seamless transfer or prevention overstate what selected evaluations establish. Source authors/organization: Hirtz, Thomas; Jafarrahmani, Farzad; Sagueni, Abdelmouksit; Zhou, Xiang; Deng, Wenping; Zhang, Liang. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

Sage decomposes statement formalization and iterates compiler/semantic feedback. Benchmark gains coexist with a large compilation-to-semantic-acceptance gap. A separate audit identifies witness injection as answer leakage; semantic gate validation uses only 45 deliberately difficult cases and additional external labeled data. This supports separate specification-fidelity checks rather than equating accepted declarations with correct intended claims.

Reported answer leakage is witness/answer injection into statement translation, not evidence of training-data contamination. Table 6 leakage 2.7% Sage vs 70.9% monolithic dual-feedback matches prose in§6.3. Adversarial, stratified human audit:threeLeanannotators, 71.1% gate/majorityagreement. External labeled benchmark accuracies 85.7% and 88.8% are different populations; do not convert selected audit into prevalence estimate.

## Methods and limits

Read cached original headings, metadata and relevant methods/results/limitations passages in this session. No experiment/artifact replication. Only expressly described table structure/layout checked; no rendered table visual was available. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://arxiv.org/abs/2609.35790v2)
- [Other linked edition or publication record](https://arxiv.org/html/2609.35790v2)
- [Other linked edition or publication record](http://arxiv.org/abs/2609.35790)

The read edition is dated 2026-09-30; the bibliography helper reports first-publication/submission date 2026-09-16.

## Reproduction

License: arXiv.org perpetual non-exclusive license
