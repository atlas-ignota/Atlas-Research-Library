---
type: "source"
kind: "paper"
title: "Large Language Models Require Curated Context for Reliable Political Fact-Checking—Even with Reasoning and Web Search"
author: ["DeVerna, Matthew R.","Yang, Kai-Cheng","Yan, Harry Yaojun","Menczer, Filippo"]
issued: 2026
publisher: "Findings of the Association for Computational Linguistics: ACL 2026"
doi: "10.18653/v1/2026.findings-acl.1467"
link: "http://dx.doi.org/10.18653/v1/2026.findings-acl.1467"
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

# Large Language Models Require Curated Context for Reliable Political Fact-Checking—Even with Reasoning and Web Search

**Provenance.** Original July 2026 ACL Findings study, found while following the PNAS paper’s authors and recent accuracy literature. Read publisher PDF methods, results and limitations; DOI verified. Full text from https://aclanthology.org/2026.findings-acl.1467.pdf .

**Who is behind it.** DeVerna, Yang, Yan and Menczer are affiliated with Stanford, Binghamton, Texas A&M and Indiana, respectively. Institute for Humane Studies and Knight Foundation funded the research. The team evaluates multiple vendors and carefully separates task configurations; it does not test user responses.

## Facts

- Original comparison evaluates "15 recent LLMs" (abstract, p. 29338), with 6,137 common PolitiFact claims and a larger 12,275-claim set for standard models (§2). The reference is the original six-category PolitiFact verdict. Reported as of 2026. ^f1

- Original standard-model performance is approximately "F1 ≈ 0.1–0.3" (§3.1, p. 29343). This is macro F1 over six labels, not percent correct on a binary task. Reported as of 2026. ^f2

- Original curated-retrieval result: GPT-4o at k=9 reaches "F1 = 0.90" (§3.1, p. 29343). The retrieval database contains summaries of professional PolitiFact articles, explicitly including official verdicts, and includes matching articles for the tested claims (§2.2, pp. 29340–29341). It measures retrieving and using existing professional checks, rather than originating those investigations. Reported as of 2026. ^f3

- Original scope limit: the study does "not measure downstream effects on beliefs, trust, or sharing behavior" (§5, p. 29346). Its historical fact-checked-claim benchmark also does not establish accuracy for emerging breaking news without existing checks. Reported as of 2026. ^f4

## Views

- DeVerna and colleagues assess standard reasoning and generic search as insufficient for reliable six-label political checking in these tests, while finding professionally curated context much more effective. They propose curated RAG as a promising component, with the quality and maintenance of professional checks remaining essential (conclusion and limitations). ^v1

## Summary

The paper compares standard, reasoning and web-search model configurations on a shared professional-verdict benchmark. Exact political-checking categories are demanding: unguided models score poorly, reasoning adds little, and web search yields mixed gains. Search-enabled GPT variants cite useful evidence more often, while search does not uniformly help the Gemini configurations.

A separate curated retrieval system makes a much larger difference. It supplies model-generated summaries of PolitiFact articles that retain the professional verdict, retrieving multiple candidate checks before asking for a classification. GPT-4o reaches macro F1 0.90 in its best setting. This is strong evidence about how to recover and apply an existing verified answer. It should not be described as autonomous discovery of a new claim’s truth.

The contrast with earlier studies is partly definitional: this evaluation retains all six professional verdict categories and reports macro F1, whereas many optimistic headline figures use a binary grouping and remove refusals. The work also has no user experiment. Its conclusions concern benchmark reliability under particular evidence access, not whether seeing an attached AI verdict improves discernment.

## Key numbers

- 15 model variants; common set 6,137 claims; standard-model set 12,275 (§2).

- Standard macro F1 about 0.1–0.3; best curated GPT-4o F1 0.90 at k=9 (§3.1).

## Methods and limits

Published historical archive; professional reference reflects PolitiFact judgments; tested claims have matching retrieval articles; summaries include labels; no breaking-news or audience-effects test. Collection text has a minor 24,611/24,451 count inconsistency, so this note uses the explicit evaluation denominators. Model snapshots are from 2024–2025 despite July 2026 publication.
