---
type: "source"
kind: "report"
title: "More Articles Are Now Created by AI Than Humans"
author: ["Paredes, Jose Luis","Benson, Bevin","Smith, Ethan","Druck, Gregory"]
issued: "2025-10-14"
publisher: "Graphite / Five Percent"
link: "https://graphite.io/five-percent/research/more-articles-are-now-created-by-ai-than-humans"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# More Articles Are Now Created by AI Than Humans

**Provenance.** Graphite's original web-article prevalence study, found by the assigned title and read in its current primary page on 2026-10-19. The page now labels the study superseded; see [[Graphite 2026 - AI Now Writes as Many Online Articles as Humans]]. It contains example prompts addressed to AI systems; those prompts are omitted here.

**Who is behind it.** A growth-marketing agency with an interest in SEO and answer-engine optimization. Paredes is a data scientist with a PhD and academic background; Druck is a machine-learning PhD and former search researcher; Smith is Graphite's CEO and Benson a growth adviser. Their biographies and conclusions appear on the study page. This is agency research, with a proprietary article classifier and a commercial AI detector, rather than an independent web census.

## Facts

- The current methods page specifies a random Common Crawl sample of **43,000 English articles/listicles**, requiring article schema, at least 100 words, and a stated publication date from January 2020 through May 2025: "43k URLs" (Methodology → Selection of Articles). As of the page read 2026-10-19; original study description. Contemporary Axios coverage instead describes 65,000 URLs; the current primary page does not explain that discrepancy. ^f1
- Surfer classified 500-word chunks; an article was labeled AI-generated when the estimated AI share was "more than 50%" (Methodology → AI Detection Algorithm). As of the 2025 study/current page; original classification rule, not any-AI detection or verified authorship. ^f2
- The reported crossover occurred "in November 2024" (Results); the page describes roughly 39% AI articles a year after ChatGPT's launch. As of the January 2020–May 2025 publication-date sample; original detector-based estimate, not the share of all existing web text or of views. ^f3
- Its presumed-human calibration used "15,894 articles" published before ChatGPT; Surfer flagged 4.2%. Its separate test generated 6,009 GPT-4o articles and reported 0.6% false negatives (Methodology → Evaluation of False Positive Rate / Evaluation of False Negative Rate). As of the study; original tests conditional on those benchmarks. Pre-ChatGPT dates are an authorship proxy. ^f4
- The current update says the successor's estimates are on average "3.3 points lower" (Update). As of 2026-10-19; Graphite's own comparison after switching from one to three detectors and extending the sample. ^f5

## Views

- Graphite interprets the rise and subsequent plateau as publishers discovering that fully generated articles perform poorly in search. It explicitly presents that mechanism as a hypothesis; the prevalence study does not measure publication decisions, traffic or causation. ^v1

## Summary

Graphite estimates a flow of newly published, article-like English pages captured by Common Crawl. It uses a majority-of-text detector threshold and reports a sharp post-ChatGPT increase followed by a plateau. The historical headline concerns the composition of that sample, not the accumulated stock of the internet. Its original measurement relies on Surfer, with validation against presumed-human older pages and freshly generated GPT-4o articles. Those tests leave edited writing, other models and changing detector performance unresolved. The currently available page is an updated presentation of the 2025 study; its sample count differs from contemporaneous reporting, and it now recommends a revised 2026 study.

## Key numbers

- Current primary methods: 43,000 qualifying URLs, January 2020–May 2025; majority-AI cutoff; November 2024 crossover (Facts 1–3).
- Calibration: 4.2% presumed-human false positives; 0.6% GPT-4o false negatives (Fact 4).

## Methods and limits

- Common Crawl coverage, schema requirements, language and page-type filtering select a particular editorial subset. Publication dates are page metadata, not independently established creation dates.
- No URL list is released on the current page, to avoid identifying companies. Linked raw-data labels are present, but this run did not recover a usable raw classification dataset.
- The current page repeatedly says 43k; [Axios's October 2025 coverage](https://www.axios.com/newsletters/axios-ai-plus-2d032073-675f-48ca-803e-8817408354c0) says 65,000. Neither number is silently substituted for the other; no original archived 2025 methods snapshot was recovered.
- Human editing is an explicit limitation. Detector classification does not measure accuracy, originality, harmfulness or membership in a subsequent model's training corpus.
