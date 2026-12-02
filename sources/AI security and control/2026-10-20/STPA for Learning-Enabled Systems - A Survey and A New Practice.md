---
type: "source"
kind: "paper"
title: "STPA for Learning-Enabled Systems: A Survey and A New Practice"
author: ["Qi, Yi","Dong, Yi","Khastgir, Siddartha","Jennings, Paul","Zhao, Xingyu","Huang, Xiaowei"]
issued: "2023-02-21"
publisher: "arXiv"
link: "https://arxiv.org/abs/2302.10588"
doi: "10.1109/ITSC57777.2023.10422520"
arxiv: "2302.10588"
edition: "arXiv:2302.10588v2, 17 July 2023"
original: "https://arxiv.org/html/2302.10588v2"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["System hazard analysis and coverage for AI"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# STPA for Learning-Enabled Systems: A Survey and A New Practice

**Provenance.** Imported from dot escher's STPA for Learning-Enabled Systems - A Survey and A New Practice.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected v 2 sections and comparison prose, no exhaustive reference reading. Issued records the helper-verified February 21 first submission; the inspected v2 edition is dated July 17, 2023. Import qualifications: Do not generalize selected STPA baseline omissions to every possible STPA analysis. No head-to-head FMEA/FTA evidence inspected. Journal/proceedings DOI metadata should come from root bib.

**Who is behind it.** Liverpool/Warwick researchers propose and compare their own DeepSTPA extension. Author footnote explicitly reports EU Horizon 2020 and UK EPSRC funding.

## Facts

- The study surveys 31 papers and extends STPA to ML-development lifecycle and layer-level control structures. Exact excerpt: "we present a systematic survey of 31 papers" (Abstract;§III survey selection). As of 2023-07-17 v 2; Original literature survey and framework proposal. ^f1
- Authors acknowledge that greater analytic scope brings increased complexity and time requirements. Exact excerpt: "comes at the cost of increased complexity and longer time requirements compared to STPA" (§V-D Comparison Methodology and Results, final paragraph). As of 2023-07-17 v 2; Original authors' qualitative comparison. ^f2

## Views

- Qi et al.: Layer-level and lifecycle control models can reveal ML-specific causal scenarios omitted by an operational-only baseline. Reasoning: Worked DRL emergency-braking case includes incomplete reward design and hyperparameter mistakes. Confidence/limits: Qualitative illustrative comparison; no measured accident reduction. ^v1

## Summary

The paper surveys STPA applications to learning-enabled systems and proposes DeepSTPA to expand scope across development stages and internal model layers. A deep-reinforcement-learning emergency-braking example adds scenarios such as incomplete reward functions and incorrect hyperparameter settings. Authors describe broader coverage than their selected STPA baseline but also increased effort and complexity. This is an analytical worked case based on a previously published system, not a new vehicle trial or randomized comparison. Its evidence supports richer hazard identification while leaving safety efficacy and comparative completeness unestablished.

## Key numbers

- The study surveys 31 papers and extends STPA to ML-development lifecycle and layer-level control structures. (Abstract;§III survey selection).

## Methods and limits

Metadata, funding, abstract/survey methods and selected §V-C/V-D text read; no control-diagram audit, underlying DRL study or numerical outcomes verified.

## Other versions and related editions

- https://doi.org/10.1109/ITSC57777.2023.10422520
- https://arxiv.org/abs/2302.10588v2
