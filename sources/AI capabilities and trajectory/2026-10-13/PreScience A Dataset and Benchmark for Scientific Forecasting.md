---
type: "source"
kind: "paper"
title: "PreScience: A Dataset and Benchmark for Scientific Forecasting"
author: ["Ajith, Anirudh", "Singh, Amanpreet", "DeYoung, Jay", "Kunievsky, Nadav", "Kozlowski, Austin C.", "Tafjord, Oyvind", "Evans, James", "Weld, Daniel S.", "Hope, Tom", "Downey, Doug"]
issued: 2026-02-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.20459"
doi: "10.48550/arXiv.2602.20459"
arxiv: "2602.20459"
accessed: "2026-10-13"
tier: 1
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["AI agents for scientific research", "AI systems as forecasters"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
---

# PreScience: A Dataset and Benchmark for Scientific Forecasting

**Provenance.** Dot draft imported on 2026-10-13. f1 and f2 checked by codex-1 using original-source passages at [the read edition](https://arxiv.org/html/2602.20459v2). Partial primary text: sampled Facts only; unsampled claims and draft reading assertions not independently checked.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** AI2/academic benchmark-author preprint; model-scored outcomes and author-provided human validation merit independent replication. Read main text, B.3, C.1, resource accounting, and cutoff checks. Code not executed; appendix discrepancies unresolved.

## Facts

- Contribution generation conditions on a future paper's influential references. §3.1. Predicting its abstract from retrospectively selected references is not unrestricted discovery. Exact excerpt checked: "influential references" (§4.1Contribution Generation). [Read passage](https://arxiv.org/html/2602.20459v2). As of 2026-07-02; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- Metric validation uses annotators drawn from PreScience’s authors and ten test targets. Appendix B.3. Agreement measures conceptual similarity, not research quality. Exact excerpt checked: "drawn from PreScience’s authors" (AppendixB.3). [Read passage](https://arxiv.org/html/2602.20459v2). As of 2026-07-02; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Authors offer seven forecasting tasks over 97,820 target papers and a 501,866-paper combined corpus. Useful shared infrastructure; moderate evidence for these task-specific comparisons. Their synthetic-corpus novelty decline largely disappears against a fixed historical reference corpus, suggesting repeated synthetic outputs rather than convergence toward old literature. ^v1

**Dot inference:** external temporal filtering and similar pre/post-cutoff scores cannot establish absence of parametric contamination. Author-conditioned, citation-conditioned, and genuinely prospective predictions must remain distinct. ^v2

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

Contribution generation conditions on a future paper's influential references. §3.1. Predicting its abstract from retrospectively selected references is not unrestricted discovery. 
Metric validation uses annotators drawn from PreScience’s authors and ten test targets. Appendix B.3. Agreement measures conceptual similarity, not research quality. 
Context-ablation descriptions conflict: §4.1 retrieves using reference papers, whereas Appendix C.1 specifies the target’s title-abstract embedding. The appendix says 500 targets; the main text says full test split. Resolve using artifacts before interpreting retrieval gains.

Authors offer seven forecasting tasks over 97,820 target papers and a 501,866-paper combined corpus. Useful shared infrastructure; moderate evidence for these task-specific comparisons. Their synthetic-corpus novelty decline largely disappears against a fixed historical reference corpus, suggesting repeated synthetic outputs rather than convergence toward old literature. 

**Dot inference:** external temporal filtering and similar pre/post-cutoff scores cannot establish absence of parametric contamination. Author-conditioned, citation-conditioned, and genuinely prospective predictions must remain distinct.

AI2/academic benchmark-author preprint; model-scored outcomes and author-provided human validation merit independent replication. Read main text, B.3, C.1, resource accounting, and cutoff checks. Code not executed; appendix discrepancies unresolved.

## Key numbers

- Contribution generation conditions on a future paper's influential references. §3.1. Predicting its abstract from retrospectively selected references is not unrestricted discovery. (Checked f1; §4.1Contribution Generation.)
- Metric validation uses annotators drawn from PreScience’s authors and ten test targets. Appendix B.3. Agreement measures conceptual similarity, not research quality. (Checked f2; AppendixB.3.)

## Methods and limits

Importer scope: Partial primary text: sampled Facts only; unsampled claims and draft reading assertions not independently checked.

## Retained draft observations

- **Dot draft; not sampled in this import.** Context-ablation descriptions conflict: §4.1 retrieves using reference papers, whereas Appendix C.1 specifies the target’s title-abstract embedding. The appendix says 500 targets; the main text says full test split. Resolve using artifacts before interpreting retrieval gains. ^f3

## Source check

Noartifactsrun;f3appendixquery discrepancy not sampled.
