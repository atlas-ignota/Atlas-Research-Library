---
type: "source"
kind: "paper"
title: "Is Grokipedia Right-Leaning? Comparing Political Framing in Wikipedia and Grokipedia on Controversial Topics"
author: ["Eibl, Philipp","Coppolillo, Erica","Mungari, Simone","Luceri, Luca"]
issued: "2026-01-21"
publisher: "arXiv"
link: "https://arxiv.org/abs/2601.15484"
arxiv: "2601.15484"
tier: 2
bib: "verified"
license: "https://creativecommons.org/licenses/by-nc-sa/4.0/"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Grokipedia sourcing, framing and correction"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Is Grokipedia Right-Leaning? Comparing Political Framing in Wikipedia and Grokipedia on Controversial Topics

**Provenance.** Preprint found in scholarly search and later studies’ references. Full v1 text and substantive appendices read in this run by a parallel reader; parent checked bibliography with bib and used the verified source text for quotations.

**Who is behind it.** Affiliations include USC Information Sciences Institute, University of Calabria, ICAR-CNR and Revelis. Funding includes Italian MUR/PNRR grants. This is a selected-topic computational preprint, not a general census of political bias.

## Facts

- Original sample: "12 articles in total (6 per platform)", on abortion, cannabis legalization, climate change, gender identity, gun control and immigration (Methodology, Data). Pages were "retrieved between November and December 2025" (same section). ^f1

- Original classifier result for this sample: both corpora were mostly classified left-leaning, with "Grokipedia consistently scoring higher" toward the right on the classifier’s 0–1 scale (Results, Political Leaning). This is a sentence classifier output, not an expert-confirmed article ideology. ^f2

- Original ordering analysis examined "top positions": nDCG on the first 18% of each article found right-classified material more prominent early in Grokipedia entries (Results, Figure 5 discussion). This outcome concerns placement within these six pairs, not reader attitude change. ^f3

## Views

- Eibl and colleagues interpret the results as a relative rightward framing shift in Grokipedia despite substantial semantic overlap. They recommend examining ordering and prominence alongside aggregate text similarity; they do not show that either corpus is politically neutral in an absolute sense. ^v1

## Summary

This deliberately narrow audit studies six politically contested US issues. It compares sections using embeddings and classifies sentences with a RoBERTa model trained on newspaper material. A separate random set of 100 pairs supplies context for semantic similarity. The political analysis and early-content ranking suggest Grokipedia can retain much topical overlap while changing emphasis.

The finding is compatible with a relative rightward shift and with both corpora receiving predominantly left-classified scores: those are different comparisons. It does not establish the rate of factual errors or that Grokipedia is right-leaning on every topic. The newspaper-to-encyclopedia transfer and selected issue frame are central limitations. No human audience or persuasion outcome is tested.

## Key numbers

- Six political issue pairs; 12 articles (Methodology, Data).
- November–December 2025 retrieval window.
- First 18% of article content in ordering analysis; separate 100-pair similarity sample.

## Methods and limits

Selected small US-focused sample; transferred political-language classifier; embedding similarity can conceal disagreement. Do not generalize these results to the full site or call sentence labels ground truth. Read as a distinct method from source-domain and multi-judge audits.
