---
type: source
kind: paper
title: "GPT-HateCheck: Can LLMs Write Better Functional Tests for Hate Speech Detection?"
author: ["Jin, Yiping", "Wanner, Leo", "Shvets, Alexander"]
issued: 2024-02-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2402.15238"
arxiv: "2402.15238"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Automated content moderation and harm labelling","Validity of AI behavioural and social evaluations","Moderation labels, disagreement and benchmark validity"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# GPT-HateCheck: Can LLMs Write Better Functional Tests for Hate Speech Detection?

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below.

**Who is behind it.** UPF NLP/ICREA authors evaluate their proposed dataset; funding not independently inspected.

## Facts

- GPT-3.5 generates tests; an NLI model validates candidates; spelling variants are excluded. "then use a natural language inference (NLI)" (§3, printed p.7869). As of 2024-05; Original study/analysis. [Source](https://aclanthology.org/2024.lrec-main.694/). ^f1

- Human functionality-label agreement was Fleiss’ κ=.05; hatefulness agreement was .63. "annotation, we obtained Fleiss’ κ=0.05 (slight)" (§4 RQ3, printed p.7873). As of 2024-05; Original study/analysis. [Source](https://aclanthology.org/2024.lrec-main.694/). ^f2

## Views

- Jin, Wanner, Shvets argue generated tests improve diversity and realism; metric proxies alone do not establish deployment relevance. Confidence is not quantified in the checked passages. ^v1

## Summary

Synthetic tests need independent validation of both label and intended functionality.

## Key numbers

- Functionality κ=.05; binarized-hate κ=.63 (p.7873).

## Methods and limits

GPT-3.5 generation, NLI filtering, separate crowdsourced annotations and expert review.

## Reading boundary and import check

PDF title/abstract, §§3/4 RQ3; appendix/code and model comparison unchecked.

Two draft facts were rechecked; other draft claims were omitted. Current bibliographic and retraction status is recorded in frontmatter; this organizer did not rerun those checks.

## Versions and references

arXiv record: [2402.15238](https://arxiv.org/abs/2402.15238). Multiple editions were not assumed to have identical results.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
