---
type: source
kind: paper
title: "Detecting Generated Native Ads in Conversational Search"
author: ["Schmidt, Sebastian", "Zelch, Ines", "Bevendorff, Janek", "Stein, Benno", "Hagen, Matthias", "Potthast, Martin"]
issued: 2024-05-13
publisher: "Companion Proceedings of the ACM Web Conference 2024"
link: "http://dx.doi.org/10.1145/3589335.3651489"
doi: "10.1145/3589335.3651489"
arxiv: "2402.04889"
accessed: 2026-10-16
license: "https://creativecommons.org/licenses/by-sa/4.0/"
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

# Detecting Generated Native Ads in Conversational Search

**Provenance.** Read arXiv v2/WWW 2024 paper and rendered Table 1, p.3. DOI and arXiv verified, one work retained. Found through native-ad detector searches. Detecting Generated Native Ads in Conversational Search - Full text.

**Who is behind it.** Webis researchers at Leipzig, Jena and Weimar; partially funded by EU OpenWebSearch.EU (101070014). Authors create the synthetic ad data and train/test their own detectors.

## Facts
- "11,303 responses remained" after filtering YouChat/Copilot output (§3); GPT-4 Turbo creates an additional "6,041 remaining search responses with native ads", restricted to one modified sentence (§3). Original 2024 dataset; checked 2026-10-16. These are generated insertions, not paid placements. ^f1
- Table 1(b), mixed test: zero-shot GPT-4 Turbo precision/recall **0.48/0.77**; fine-tuned all-MiniLM-L6-v2 **0.99/0.91**; all-mpnet-base-v2 **0.98/0.97**. Header: "Detection effectiveness" (Table 1, p.3); row/columns visually verified. Original, 2024. ^f2
- Human annotators agreed that **26 of 50** sampled GPT-4 false positives had advertising character: "some of the original responses from YouChat and Copilot already use advertising language prior to any insertions" (§5). Original, 2024; this is a selected-error audit, not a population prevalence estimate. ^f3

## Views
- Authors argue client-side ad blockers may detect generated native ads, but say "our results are limited to GPT-4’s current" advertising style and insertion prompt (§6). Their conclusion is conditional on the insertion process. ^v1

## Summary
The study asks whether ads blended into conversational search answers can be detected automatically. It collects commercial keyword queries and organic responses, then instructs GPT-4 Turbo to weave a selected brand and promotional qualities into one sentence. Two kinds of detector are compared: zero-shot instruction models asked to identify advertising, and sentence transformers fine-tuned on neighbouring sentence pairs with a classification layer.

The trained small models substantially outperform the tested general models on the mixed test split. However, their training and testing share the same synthetic ad-production procedure. Ad insertion can introduce recurring transitions and rhetorical patterns that are easier to learn than the commercial intent of naturally occurring text. Advertising-like wording also exists in baseline search responses, making the nominal negative label imperfect. This contributes to low apparent precision for general models and complicates claims about false positives.

## Key numbers
- Mixed-split precision/recall are in Facts; neither precision nor one-minus-precision is a false-positive rate.
- Dataset split: 70% train, 15% validation, 15% test, grouped by advertised item; ten additional held-out-topic tests (§3).

## Methods and limits
GPT-4 here means Turbo with April 2023 knowledge cutoff; the paper does not identify a dated API checkpoint. No browsing defender, hidden web ad, purchase task or election-research task is tested. This does not reproduce the private claim of approximately 30% detection at 10% false positives.
