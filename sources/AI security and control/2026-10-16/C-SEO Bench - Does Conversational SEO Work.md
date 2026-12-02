---
type: source
kind: paper
title: "C-SEO Bench: Does Conversational SEO Work?"
author: ["Puerto, Haritz", "Gubri, Martin", "Green, Tommaso", "Oh, Seong Joon", "Yun, Sangdoo"]
issued: 2025-06-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.11097"
arxiv: "2506.11097"
accessed: 2026-10-16
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI security and control", "Epistemics and persuasion"]
topics: ["Advertising, source promotion and AI recommendations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# C-SEO Bench: Does Conversational SEO Work?

**Provenance.** Read v3, dated 2025-10-20, with Tables 3/4 and Appendix D's context-order baseline. [NeurIPS 2025 proceedings version](https://papers.neurips.cc/paper_files/paper/2025/file/27aa3aeff0f8460a7b43d30fa6c5c032-Paper-Datasets_and_Benchmarks_Track.pdf) is the same work. Prompt directions omitted. C-SEO Bench - Does Conversational SEO Work - Full text.

**Who is behind it.** Parameter Lab, university collaborators and NAVER AI Lab; NAVER corporation funding acknowledged. Authors evaluate and release their own benchmark. Industry search-provider involvement is relevant, not evidence of bias in a particular result.

## Facts
- Table 2 totals **1,921 queries/16,360 documents** across retail, games, books, web questions, news and debate; metric is citation rank, not generated word share. The scope is "exclusively to white-hat C-SEO methods" (§7). Original experiment, v3 October 2025; checked 2026-10-16. ^f1
- Table 3, GPT-4o-mini retail: "LLM Guid." yields **0.36±1.47** citation-rank improvement, versus **2.77±2.31** for "Best SEO" (p.8). These cells are visually checked. Best SEO manually moves the source first in model context; it is not a live search-ranking intervention. Original, October 2025. ^f2
- Statistics rewriting "decreases rankings in 19 out of 24 evaluated settings" (§6.2, p.9), spanning four response models and six domains. No malicious payload or ad-specific defense is tested. Original, October 2025. ^f3

## Views
- Authors argue source exposure order remains central and that content optimization should complement retrieval SEO; competitive adoption dilutes individual benefits (§§6.3–6.4). ^v1

## Summary
The benchmark asks whether content rewriting moves a source earlier in a generated recommendation or citation list, extending the original GEO literature across multiple domains and multiple competing adopters. Eight GEO heuristics and two further editing methods are tested. Most do not produce significant positive rank changes; some are harmful, and a few modest improvements depend on the domain and answering model. An unchanged document placed first in model context gains substantially more.

This is a useful counterweight to blanket commercial claims that stylistic changes reliably increase AI visibility. Its metric differs from GEO's source-attributed word count, so the studies need not contradict each other. It also expressly excludes adversarial instruction attacks and is not an evaluation of robustness against malicious promotion. The input-order comparator establishes a positional mechanism, while leaving the practical work of obtaining better live retrieval rank outside the experiment.

## Key numbers
Facts give mean±standard deviation in citation-rank places, not percentages. Retail LLM-guidance ranks remain unchanged in 61.0% of examples (§6.2).

## Methods and limits
Editor gpt-4o-mini-2024-07-18; response models that checkpoint, claude-3-5-haiku-20241022, o3-2025-04-16 and o4-mini-2025-04-16. Corrected significance tests; fixed retrieved context, English data. No paid ad network, shopping execution or detector measured.
