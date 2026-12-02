---
type: "source"
kind: "paper"
title: "From Funding to Findings (FIND): An Open Database of NSF Awards and Research Outputs"
author: ["Smith, Kazimier","Lu, Yucheng","Fan, Qiaochu"]
issued: 2025-10-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.10336"
doi: "10.48550/arXiv.2510.10336"
arxiv: "2510.10336"
accessed: 2026-10-16
tier: 2
areas: ["The field","Epistemics and persuasion"]
topics: ["Metascience and research funding experiments"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# From Funding to Findings (FIND): An Open Database of NSF Awards and Research Outputs

## Provenance

Imported from dot 2026-10-16/From Funding to Findings - Linked Outputs Are Not Causal Returns.md; draft reader: dot (OpenAI assistant; exact serving model not exposed). Read fetched v2 methods and experiments (§§5–6); figures, released data and code were not independently checked. [Read-edition source](https://arxiv.org/html/2510.10336v2). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

Smith, Lu and Fan introduce and evaluate their own academic linkage dataset. Coverage and prediction performance are creator-reported; released data, code and extraction accuracy were not independently audited here.

## Facts

- Crossref/PAR linkage matches 224,524 of 525,927 awards, "42.7%" (§5.2). Coverage varies across periods and disciplines; unmatched awards cannot be classified as unproductive. As of 2026-10-16; original source. ^f1
- Citation prediction uses a "60%" training split (§6.1), with 20% validation and 20% testing through stratified sampling. Reported LightGBM AUC 0.818 concerns citation occurrence, not scientific value or causal grant effects; this is not a documented temporal holdout. As of 2026-10-16; original source. ^f2
- GPT-4.1-nano scores extracted goal–finding pairs from abstracts, with "the median pair has a score of 20" (§6.2). All-pairs construction includes mismatches; this is not a 20% project-success rate. As of 2026-10-16; original source. ^f3

## Views

Authors propose policy changes or reporting language as explanations for rising alignment scores. They acknowledge language dependence; explanations remain hypotheses, without rejected-grant comparison or causal identification. ^v1

## Summary

FIND links NSF awards to publications and enriches them with downstream metadata. A match is an observed reporting/linkage result rather than proof that funding caused a discovery. Its experiments predict whether linked work has citations and use an LLM to score abstract-derived goals against findings. The stratified split is not an established temporal validation, and all-pairs scoring deliberately includes goal–finding mismatches. Coverage varies by time and discipline, making missingness central to any comparison.

## Key numbers

224,524/525,927 awards linked, 42.7% (§5.2); 60/20/20 training/validation/test split and LightGBM AUC 0.818 for citation occurrence (§6.1); median goal–finding pair score 20 (§6.2).

## Methods and limits

No rejected-grant counterfactual or causal identification. Abstract reporting, incomplete matching, LLM extraction and conservative proposal selection can affect scores.

## Edition

Read [v2, September 14, 2026](https://arxiv.org/html/2510.10336v2); frontmatter records the verified October 11, 2025 original submission. Draft reader also reported reading v1 appendix prompts; this importer did not check those prompts.
