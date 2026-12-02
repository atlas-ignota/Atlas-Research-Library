---
type: "source"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Evaluating Commercial AI Chatbots as News Intermediaries"
author: ["Suzgun, Mirac","Shen, Emily","Bianchi, Federico","Spangher, Alexander","Icard, Thomas","Ho, Daniel E.","Jurafsky, Dan","Zou, James"]
issued: "2026-05-21"
publisher: "arXiv"
arxiv: "2605.22785"
link: "http://arxiv.org/abs/2605.22785"
kind: "paper"
license: "CC BY 4.0"
tier: 1
---

# Evaluating Commercial AI Chatbots as News Intermediaries

**Provenance.** Original arXiv 2605.22785v1, DOI-free preprint; bib verified. Methods/results and limitations read. Evaluating Commercial AI Chatbots as News Intermediaries - Full text preserves licensed HTML text.

**Who is behind it.** Stanford-led team; Shen independent; Bianchi/Zou affiliated with Together AI; Suzgun acknowledges Google fellowship. BBC disclaims participation/endorsement. No peer-review venue verified.

## Facts

- Original tests "February 9–22, 2026": "2,100 factual questions",12,600 model-question instances (Abstract). English, French, Arabic, Hindi, Russian, Turkish; same-day BBC reporting. ^f1
- Original February 2026 five-option MC result: "grand mean accuracy was 88.1%" (§3.1); correct-option accuracy, not free-answer any-error/significant/sourcing-error prevalence. ^f2
- Original separate 6 April 2026 validation:850 pairs; "MC accuracy was 86.9% while FR accuracy was 70.2–71.1%" (§2.5), depending on LLM judge. Not the February sample. ^f3

## Views

- Authors argue retrieval infrastructure and question format matter substantially; high MC scores can conceal regional/adversarial weaknesses. ^v1

## Summary

Gemini 3 Flash/3 Pro, Grok 4, Claude 4.5 Sonnet, GPT-5, GPT-4o mini tested through APIs with native search. Gemini 3 Flash generated 25 questions/region/day. April validation uses three LLM graders; no human-validated labels. Missing Gemini Pro cells reduce 900 expected pairs to 850.

## Methods and limits

All requests US-based; one publisher/generator; topic/language confounding; acknowledged gold-label ambiguities; no matched human baseline. Citation presence is not correctness. Taxonomy grader versions conflict between Table 1/Appendix H; category estimates not imported.
