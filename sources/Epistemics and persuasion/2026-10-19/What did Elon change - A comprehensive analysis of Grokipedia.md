---
type: "source"
kind: "paper"
title: "What did Elon change? A comprehensive analysis of Grokipedia"
author: ["Triedman, Harold","Mantzarlis, Alexios"]
issued: "2025-11-12"
publisher: "arXiv"
link: "https://arxiv.org/abs/2511.09685"
arxiv: "2511.09685"
tier: 1
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Grokipedia sourcing, framing and correction"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# What did Elon change? A comprehensive analysis of Grokipedia

**Provenance.** Cornell Tech preprint, found through searches and subsequent papers’ citations. Read v1 HTML and PDF, including methods, results, limitations and appendix examples; bibliography verified with bib. Dataset: https://huggingface.co/datasets/htriedman/grokipedia-v0.1-dump ; code: https://github.com/htried/wiki-grok-comparison .

**Who is behind it.** Cornell Tech researchers studying information integrity. Triedman discloses part-time contracting for Wikimedia Enterprise and says the work was independent of Wikimedia Enterprise and the Wikimedia Foundation. This is an observational preprint, not an xAI audit or a representative human accuracy assessment.

## Facts

- Original measurement, 28–30 October 2025: scraped 883,858 articles, reported as 99.8% of the launch corpus (Introduction; §2.1). The source describes a "nearly-full scrape" (Abstract). Comparison uses the 28 October Wikimedia Enterprise dump, joined by exact title. ^f1

- Original similarity measurement, October 2025 snapshot: mean best-matching chunk cosine similarity was 0.90 for articles carrying the Wikipedia CC footer and 0.77 without it (§3.2); these are embedding scores, not percentages of verbatim copied words. Authors also document "verbatim transcriptions" with and without attribution, including a shared typo in Mejia Thermal Power Station (§3.2, Table 1). ^f2

- Original source-quality measurement, October 2025: 5.5% of Grokipedia articles versus 0.6% of matched Wikipedia articles contained at least one source categorized "blacklisted" by English Wikipedia (§3.4.1). For the non-CC subset the corresponding figures were 11.7% versus 0.9%. These are article prevalences, distinct from citation shares. ^f3

- Original domain-score measurement, October 2025: 12,522 citations fell in the Lin et al. reliability-score interval 0–0.2, about 0.03% of all Grokipedia citations (§3.4.2). The authors emphasize incomplete score coverage. Separately, they found "1,050 citations" to shared Grok chatbot conversations (§3.4.3). ^f4

- Original subset measurement, October 2025: 2,056 matched controversial-topic articles; 85.5% contained a generally-unreliable-domain citation and 21.7% a blacklisted-domain citation (§3.6). The paper reports "42 citations" to Stormfront and 34 to InfoWars across its corpus (Introduction). Domain counts alone do not establish what the cited passage endorses. ^f5

## Views

- Triedman and Mantzarlis interpret the launch as both a derivative of Wikipedia and a partly ideological project, with explicit qualifications (§4). They propose possible "LLM auto-citogenesis" when Grokipedia uses Grok conversations as evidence (§3.4.3); this is a hypothesized feedback mechanism, not demonstrated downstream training contamination. ^v1

## Summary

The study supplies the broadest launch-era comparison found in this review. It combines nearly complete scraping with chunk embeddings and two external domain-rating systems. The distinction between articles carrying a Wikipedia attribution footer and those without one organizes much of the result: the latter diverge more in wording and show larger sourcing differences. The paper identifies direct textual matches as well as high semantic similarity, which must remain separate measures.

Grokipedia has more text and references per matched article, but also a larger share and prevalence of sources rated poorly by the selected lists. The authors inspect controversial topics, elected officials and a random 30,000-article subset. These analyses suggest rewriting concentrates in biographies, politics, society and history, including articles ranked highly by Wikipedia’s quality model. Their political examples are suggestive rather than a corpus-wide ideological classifier. Crucially, the paper does not verify each reference or establish how often Grokipedia makes false claims. Its quality labels characterize domains; legitimate critical use of a disreputable domain is possible. Later snapshot studies should not be treated as replications of the identical corpus.

## Key numbers

- 883,858 scraped pages; 99.8% of launch pages (§2.1).
- Mean chunk similarities 0.90 / 0.77, with / without CC footer (§3.2).
- Blacklisted-source article prevalence 5.5% / 0.6%, Grokipedia / Wikipedia (§3.4.1).
- 12,522 very-low-score citations; 1,050 Grok-conversation citations (§§3.4.2–3.4.3).

## Methods and limits

Uses 250-token chunks with 100-token overlap and Google EmbeddingGemma; domain ratings are incomplete and contestable, not final judgments. Semantic matching can miss subtle framing. Exact-title matching and the launch snapshot restrict scope. The 30,000-page topic/quality analysis is a subsample. The reported CC/non-CC counts do not sum to the entire scrape; no missing-case reconciliation is supplied. Full text: What did Elon change - A comprehensive analysis of Grokipedia - Full text.
