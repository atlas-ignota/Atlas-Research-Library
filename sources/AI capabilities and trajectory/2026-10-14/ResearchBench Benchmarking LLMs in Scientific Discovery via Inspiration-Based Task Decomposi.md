---
type: source
kind: paper
title: "ResearchBench: Benchmarking LLMs in Scientific Discovery via Inspiration-Based Task Decomposition"
author: ["Liu, Yujie","Yang, Zonglin","Xie, Tong","Ni, Jinjie","Gao, Ben","Li, Yuqiang","Tang, Shixiang","Ouyang, Wanli","Cambria, Erik","Zhou, Dongzhan"]
issued: "2025-03-27"
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.21248"
arxiv: "2503.21248"
license: "CC BY 4.0"
accessed: 2026-10-14
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research benchmarks and reproduction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ResearchBench: Benchmarking LLMs in Scientific Discovery via Inspiration-Based Task Decomposition

**Provenance.** Benchmark-developer preprint, exact arXiv v1 HTML. Appendix contains example prompts addressed to models, treated only as source data. Reading scope: Read header, abstract, expert validation, retrieval/generation setup, scoring prompt, conclusion and funding; figures/code not inspected.

**Who is behind it.** Shanghai AI Laboratory and Chinese/Singaporean university researchers; Shanghai Municipal Science and Technology Major Project, Shanghai AI Lab and Singapore Ministry of Education support. Authors advocate inspiration-based hypothesis composition and evaluate their benchmark.

## Facts

- The evaluation averages over "1,386 benchmark papers"; five PhD students audit 62 extracted decompositions (§§3.4,4.1). (§3.4; §4.1; as of 2025-03-27; original source). ^f1
- Retrieval selects from "75 papers" per candidate set, each represented by title and abstract (§4.1). (§4.1; as of 2025-03-27; original source). ^f2

## Views

- Liu and colleagues propose retrieval, composition and ranking as near-sufficient components of hypothesis formulation, and describe LLMs as sources of candidate hypotheses. This framing does not establish valid autonomous experimental discovery. ^v1

## Summary

ResearchBench decomposes a retrospective scientific task around the inspirations and hypotheses associated with existing work. That can reveal whether systems combine supplied material in useful ways, while making the answer space more conditioned than unrestricted discovery. Recovering a known hypothesis is not the same as producing a novel, valid result prospectively. A research-automation claim needs separate evidence for experimental execution, evaluation independence and realized scientific value.

Liu and colleagues propose retrieval, composition and ranking as near-sufficient components of hypothesis formulation, and describe LLMs as sources of candidate hypotheses. This framing does not establish valid autonomous experimental discovery.

Library assessment based on the imported draft and sampled checks: Retrospective extraction knows the published answer. Supplied inspirations disconnect generation results from retrieval failures. Pairwise ranking contrasts the published hypothesis with synthetic negatives, not independently validated alternative discoveries.

The stated Hit Ratio denominator is all candidates, inconsistent with reported recovery percentages; verify implementation before reuse. Generation percentages normalize keypoint-match scores rather than count successful discoveries.

2024 publications do not ensure uncontaminated evaluation: Appendix A.6 includes mid-2024 or unspecified model cutoffs.

Retrospective decomposition of published papers; generation supplied ground-truth inspiration papers, evaluated by matching published keypoints. Ranking contrasts published hypotheses against synthetic negatives. No prospective discovery or experimental validation.

Read header, abstract, expert validation, retrieval/generation setup, scoring prompt, conclusion and funding; figures/code not inspected.

## Key numbers

- See Facts for the checked parameters and outcome definitions; no additional numerical claim is retained here.

## Methods and limits

Retrospective decomposition of published papers; generation supplied ground-truth inspiration papers, evaluated by matching published keypoints. Ranking contrasts published hypotheses against synthetic negatives. No prospective discovery or experimental validation.

## Source check

Two quoted draft facts were checked against the primary text. Formula describes Hit Ratio denominator as all candidates, while prose reports high true-inspiration recovery; do not reuse as an unambiguous metric without code verification. Generation has supplied true inspirations, so it is not end-to-end retrieval-to-discovery success.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2503.21248v1)
