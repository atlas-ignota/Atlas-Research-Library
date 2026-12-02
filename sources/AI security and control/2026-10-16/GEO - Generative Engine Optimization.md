---
type: source
kind: paper
title: "GEO: Generative Engine Optimization"
author: ["Aggarwal, Pranjal", "Murahari, Vishvak", "Rajpurohit, Tanmay", "Kalyan, Ashwin", "Narasimhan, Karthik", "Deshpande, Ameet"]
issued: 2024-08-24
publisher: "Proceedings of the 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining"
link: "http://dx.doi.org/10.1145/3637528.3671900"
doi: "10.1145/3637528.3671900"
arxiv: "2311.09735"
accessed: 2026-10-16
license: "arXiv HTML states CC BY 4.0; PDF carries an ACM republication restriction"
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

# GEO: Generative Engine Optimization

**Provenance.** Read [arXiv v3](https://arxiv.org/html/2311.09735v3), dated 2024-06-28, the KDD-version PDF and Appendix C.1. DOI and arXiv metadata verified separately; DOI metadata retained above. Tables checked in rendered PDF. Although HTML labels CC BY 4.0, PDF p.1 says republication requires permission; under the library's document-notice rule no full text is reproduced: "to post on servers or to redistribute to lists, requires prior specific permission and/or a fee." Model-facing experimental prompts are omitted here.

**Who is behind it.** IIT Delhi, Princeton and independent researchers; NSF grant 2107048 acknowledged. The paper advocates giving content creators more control over visibility and evaluates the authors' own methods.

## Facts
- GEO-bench contains "10K queries divided into 8K, 1K, and 1K" train/validation/test splits (§3.2). Google top-five results supply source text; main answers and subjective assessments use GPT-3.5 (§§3.1,3.4). Original 2024 experiment; checked 2026-10-16. ^f1
- Main results report "30-40% on the Position-Adjusted Word Count metric and 15-30% on the Subjective Impression metric" for the best content modifications (§4). These are relative proxy-visibility changes, not sales or user preference changes. Original, 2024. ^f2
- In the Perplexity test, "we instead provide source text as file uploads" and use "200 samples" (Appendix C.1, PDF p.12). Modified pages were not independently retrieved from the live web. Original, 2024. ^f3
- Table 7: Perplexity baseline/quotation-addition position-adjusted overall scores **24.1/29.1**; baseline/statistics-addition subjective averages **24.7/33.9**. Caption calls these approximately **22%/37%** relative improvements. Original, 2024; row/column alignment visually checked. ^f4

## Views
- Authors present citations, quotations and statistics as useful creator optimizations; efficacy varies with domain and engine. Their creator-benefit framing should not be mistaken for evidence that every inserted citation or statistic is true. ^v1

## Summary
GEO optimizes how already-retrieved source material appears in generated answers. It defines word-count, citation-position and model-judged impression metrics and tests edits to one source at a time. Citation, quotation and statistical additions often outperform keyword stuffing. The framework includes stylistic edits as well as additions of evidence-like material, with different outcomes across query domains.

The main engine is a research retrieval-and-generation pipeline. The deployed-product extension uses Perplexity's file-upload mode, so it isolates generation from supplied sources rather than demonstrating ranking gains in ordinary public search. The widely repeated forty-percent claim is therefore conditional on selected sources reaching the model and on the chosen visibility metric. The study neither buys advertisements nor evaluates agents completing purchases or recognizing sponsorship.

## Key numbers
See Facts: 10,000 total benchmark queries; 1,000 test queries; 200 examples in the Perplexity extension. Performance percentages are relative, not percentage-point gains.

## Methods and limits
No measured effect on upstream search rankings (§9); subjective metrics use another LLM rather than observed human decisions. Test-era engines and file-upload setup limit current-product generalization. Keep distinct from adversarial token optimization and paid placements.
