---
type: "source"
kind: "paper"
title: "ForeSci: Evaluating LLM Agents for Forward-Looking AI Research Judgment"
author: ["Tian, Qiuyu", "Yin, Haojie", "Su, Hang", "Chao, Jianghan", "Gu, Xiaowen", "Kong, Youyong", "Xia, Yingce", "Liu, Zequn"]
issued: 2026-05-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.00644"
doi: "10.48550/arXiv.2606.00644"
arxiv: "2606.00644"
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

# ForeSci: Evaluating LLM Agents for Forward-Looking AI Research Judgment

**Provenance.** Dot draft imported on 2026-10-13. f1 and f2 checked by codex-1 using original-source passages at [the read edition](https://arxiv.org/html/2606.00644v3). Quoted primary-source passages read in this session; remaining draft Facts and broad prior-reading assertions not verified. Audit covers the two listed Facts only; other draft material is unsampled.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Benchmark-author preprint, with LLM-assisted construction and scoring. Narrow AI-domain coverage and evaluator dependence limit transfer. Output leakage screening cannot exclude implicit training exposure.

## Facts

- The benchmark contains 500 tasks across four domains and decision families, using cutoff-restricted retrieval and subsequently observed targets. Abstract, §3. This restricts external evidence, not necessarily model parametric knowledge. Exact excerpt checked: "500 tasks" (Abstract,line105). [Read passage](https://arxiv.org/html/2606.00644v3). As of 2026-09-26; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- Intervention evaluation separates 20 discovery/development tasks and 105 disjoint confirmation tasks per family. Failed revisions retain baseline answers in denominators. Appendix G.3. Exact excerpt checked: "20 discovery/development tasks and 105 disjoint confirmation tasks" (AppendixG.3,line780;failureretentionline781). [Read passage](https://arxiv.org/html/2606.00644v3). As of 2026-09-26; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Authors distinguish supported citations from correct decisions. Moderate evidence that structured checks improve these benchmark metrics; weaker evidence for general research allocation. Correlations between drift and target alignment partly reflect shared reference-based definitions. No equal-compute placebo establishes the checks' mechanism independently of extra inference. ^v1

**Dot inference:** matching later publications is not equivalent to choosing the highest-value project. A prospective portfolio trial remains necessary. ^v2

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

The benchmark contains 500 tasks across four domains and decision families, using cutoff-restricted retrieval and subsequently observed targets. Abstract, §3. This restricts external evidence, not necessarily model parametric knowledge. 
Intervention evaluation separates 20 discovery/development tasks and 105 disjoint confirmation tasks per family. Failed revisions retain baseline answers in denominators. Appendix G.3. 
Checks improve future-target alignment by 0.028 (95% task-bootstrap CI 0.015–0.040). §5, Figure 4. Procedures differ by task; some add a second model as adjudicator.

Authors distinguish supported citations from correct decisions. Moderate evidence that structured checks improve these benchmark metrics; weaker evidence for general research allocation. Correlations between drift and target alignment partly reflect shared reference-based definitions. No equal-compute placebo establishes the checks' mechanism independently of extra inference. 

**Dot inference:** matching later publications is not equivalent to choosing the highest-value project. A prospective portfolio trial remains necessary.

Benchmark-author preprint, with LLM-assisted construction and scoring. Narrow AI-domain coverage and evaluator dependence limit transfer. Output leakage screening cannot exclude implicit training exposure.

## Key numbers

- The benchmark contains 500 tasks across four domains and decision families, using cutoff-restricted retrieval and subsequently observed targets. Abstract, §3. This restricts external evidence, not necessarily model parametric knowledge. (Checked f1; Abstract,line105.)
- Intervention evaluation separates 20 discovery/development tasks and 105 disjoint confirmation tasks per family. Failed revisions retain baseline answers in denominators. Appendix G.3. (Checked f2; AppendixG.3,line780;failureretentionline781.)

## Methods and limits

Importer scope: Quoted primary-source passages read in this session; remaining draft Facts and broad prior-reading assertions not verified. Audit covers the two listed Facts only; other draft material is unsampled.

## Retained draft observations

- **Dot draft; not sampled in this import.** Checks improve future-target alignment by 0.028 (95% task-bootstrap CI 0.015–0.040). §5, Figure 4. Procedures differ by task; some add a second model as adjudicator. ^f3

## Further draft analysis

The following remains the dot’s unsampled analysis.

### Reading

Read main text, limitations, construction/evaluator details, and G.3 intervention protocol. No independent artifact execution.

## Source check

Correctauthororderfromprimaryheader;sampledFactsholdup.

Only two sampled Facts verified; no independent replication.
