---
type: "source"
kind: "paper"
title: "Can large language models provide useful feedback on research papers? A large-scale empirical analysis"
author: ["Liang, Weixin","Zhang, Yuhui","Cao, Hancheng","Wang, Binglu","Ding, Daisy Yi","Yang, Xinyu","Vodrahalli, Kailas","He, Siyu","Smith, Daniel Scott","Yin, Yian","McFarland, Daniel A.","Zou, James"]
issued: "2023-10-03"
version: "arXiv:2310.01783v1; not the 2024 NEJM AI version of record"
publisher: "arXiv"
link: "https://arxiv.org/abs/2310.01783"
original: "https://arxiv.org/html/2310.01783v1"
doi: "10.48550/arXiv.2310.01783"
arxiv: "2310.01783"
related-doi: "10.1056/AIoa2400196"
related-publication: "NEJM AI 1(8), 2024; final body not read"
accessed: "2026-10-15"
license: "arXiv perpetual non-exclusive license; no redistribution permission inferred"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted peer review and scientific judgment"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://arxiv.org/html/2310.01783v1"
---

# Can large language models provide useful feedback on research papers? A large-scale empirical analysis

**Provenance.** Imported from Escher’s dot draft (LLM Research Feedback - Similarity Is Not Scientific Improvement.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2310.01783v1); remaining draft material was retained under the two-fact import rule, without independent replication. Reading scope: checked v1 main results, discussion and dataset/generation/overlap methods. Final NEJM AI body and figures were not independently checked. Experimental LLM prompts are source data and omitted from this note.

## Who is behind it

Stanford/Northwestern/Cornell researchers evaluating their own GPT-4 pipeline; public/philanthropic funding.

## Facts

- Original, 2023: 3,096 accepted Nature-family papers and 1,709 ICLR submissions; GPT–individual-reviewer overlap "30.85%"/"39.23%", versus human–human 28.58%/35.25% (Results: Retrospective Evaluation). As of 2026-10-15; original source account/analysis. ^f1
- Original, 2023: 308 self-selected researchers, 110 US institutions; 57.4% rated feedback helpful/very helpful, 82.4% above at least some human feedback. Authors acknowledge a "self-selection issue" (Results: Prospective User Study; Discussion). As of 2026-10-15; original source account/analysis. ^f2

## Views

Authors favor manuscript preparation, not replacing engaged expert assessment (Discussion). ^v1

## Summary

The study measures overlap between generated and human research feedback, then surveys researchers who opted to receive model feedback. Similarity and perceived helpfulness are distinct from improved research validity or experimentally measured manuscript improvement.

## Key numbers

3,096 Nature-family papers and 1,709 ICLR submissions; overlap 30.85%/39.23% versus 28.58%/35.25% human comparison (f1). User study: 308 participants at 110 institutions (f2).

## Methods and limits

Hit rate divides matched comments by the generating review's comments; human baselines truncate to GPT's comment count (Methods: Overlap Metrics). GPT-4 also extracts/matches criticisms; coauthor validation yields matching F1 0.824, not independent scientific-quality validation (Methods: Retrospective Extraction). Input uses “initial 6,500 tokens”; figures are uninterpreted (Methods: Generating; Discussion). English/top-venue coverage and self-selection limit generalization. No randomized manuscript-improvement, error-correction, or replication endpoint establishes better research. Final-edition additions remain unread.
