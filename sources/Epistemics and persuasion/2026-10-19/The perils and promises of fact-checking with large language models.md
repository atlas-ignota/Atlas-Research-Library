---
type: "source"
kind: "paper"
title: "The perils and promises of fact-checking with large language models"
author: ["Quelle, Dorian","Bovet, Alexandre"]
issued: "2024-02-07"
publisher: "Frontiers in Artificial Intelligence"
doi: "10.3389/frai.2024.1341697"
arxiv: "2310.13549"
link: "http://dx.doi.org/10.3389/frai.2024.1341697"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted fact-checking: performance and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The perils and promises of fact-checking with large language models

**Provenance.** Original early benchmark, found through DeVerna’s references. Read publisher HTML, including methods, conclusion and disclosures; DOI verified. Preprint: https://arxiv.org/abs/2310.13549 . Retained text uses HTML because PDF extraction drops numerical glyphs in numerous passages.

**Who is behind it.** University of Zurich mathematical-modelling and Digital Society Initiative researchers. The authors declare no financial support and no commercial/financial conflict. This is a benchmark of model classifications and retrieval strategies, not an experiment on readers.

## Facts

- Original PolitiFact test contains "3,000 unique fact-checks", sampled as 500 per each of six original labels (§2.2.1). The reference is PolitiFact’s professional published verdict, not a fresh independent panel. Reported as of 2024-02-07. ^f1

- Original retrieval protocol excludes direct answer leakage from the source domain: "any results from PolitiFact are excluded" from Google results (§2.2.1). GPT-3.5/4 baselines are compared with ReAct-style tool use; a separate Data Commons experiment compares multilingual and English-translated claims. Reported as of 2024-02-07. ^f2

- Original summary of baseline performance: "63–75% accuracy on average" without contextual information (§4, Conclusion). This coarse binary classification result must be distinguished from exact six-category agreement, reported separately in Table 1. Reported as of 2024-02-07. ^f3

## Views

- Quelle and Bovet argue that relevant retrieved context can materially improve checking, particularly acceptance of true claims, but that careless use can amplify misinformation. They emphasize evidence quality and interpretation rather than treating the fluent explanation as a reliability guarantee (§4). ^v1

## Summary

This study is an early systematic comparison of GPT-based checking with and without external context. It uses a class-balanced sample of PolitiFact claims, retaining the original six-category professional reference while also reporting a coarser binary task. It additionally examines language effects using Data Commons material. The central result is conditional: baseline models show some truth discrimination, and context/reasoning tools can improve results, but performance varies by task and available evidence.

The exclusion of PolitiFact pages from Google search is an important experimental distinction from later curated-retrieval work that deliberately supplies existing professional verdicts. It reduces direct copying of the benchmark answer via search, without proving that similar claims or checks were absent from training data or other sites. The six-label and binary outcomes answer different questions. The authors’ 63–75% conclusion should not be interpreted as precise agreement with all professional nuance. No part of this evaluation measures whether users accept the explanations, improve discernment or change sharing.

## Key numbers

- 3,000 PolitiFact claims; 500 per original verdict category (§2.2.1).

- 63–75% coarse classification accuracy in the conclusion; exact-label results are separate (§4, Table 1).

## Methods and limits

Historical models and selected benchmark claims; potential training contamination; coarse versus exact-label outcome; multilingual/reference heterogeneity. Table-cell performance values are not imported here because the fetched PDF loses numbers and the HTML table alignment was not independently checked against a page image.
