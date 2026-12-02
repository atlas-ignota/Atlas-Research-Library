---
type: source
kind: post
title: "Pretraining progress is mostly coming from data"
author: ["Patel, Dwarkesh","Han, Jerry"]
issued: 2026-09-08
publisher: "Dwarkesh Podcast blog"
link: "https://www.dwarkesh.com/p/pretraining-progress-is-mostly-data"
accessed: 2026-10-12
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: unknown
status: unreviewed
standing: noncanonical
---

# Pretraining progress is mostly coming from data

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below.

**Who is behind it.** Patel/Han author-run research blog; non-peer-reviewed exploratory ablations. Funding disclosure not located in read text.

## Facts

- Runs share GPT-2 tokenizer and 2048 context length, excluding gains from those dimensions. "a shared tokenizer and context length" (Methodology). As of 2026-09-08; Original source's statement or analysis. [Source](https://www.dwarkesh.com/p/pretraining-progress-is-mostly-data). ^f1

- Joint 2019–2025 annual compute-efficiency gain is 1.57×; it is not the product of separate annual model/data gains. "Measured jointly, we observe a 1.57x YoY CEG" (Methodology, compute multipliers; footnote 7). As of 2026-09-08; Original source's statement or analysis. [Source](https://www.dwarkesh.com/p/pretraining-progress-is-mostly-data). ^f2

## Views

- Patel, Han caution that small scales, fixed recipes and benchmark choice omit important forms of progress. Confidence is not quantified in the checked passages. ^v1

## Summary

Patel and Han compare year-representative public recipes and corpora from 2019–2025 while fixing tokenizer and context length. At tested scales, data changes deliver more compute-efficiency improvement than architecture and recipe changes. They evaluate capabilities using OLMES rather than comparing losses on different corpora.

The joint annual gain is 1.57×; separate model and data multipliers should not be multiplied as a substitute. The exploratory result depends on selected recipes, corpora, benchmarks and limited tuning at compute budgets up to 10^19 FLOPs. Long-context gains, inference optimizations, tokenizer improvements and other data collection are outside scope. The article helps separate historical improvement at a controlled scale while leaving frontier-scale efficiency and future progress uncertain.

## Key numbers

- 1.57× joint annual gain (Methodology/footnote 7);context 2048 (Methodology).

## Methods and limits

OLMES benchmarks; nominal 6 ND compute; limited hyperparameter tuning and recipe selection.

## Earlier import boundary and check

Read article methodology and footnotes; code, embedded data and multiplier plots not audited.

Two draft facts were rechecked; other draft claims were omitted. Page/document metadata was read; no retraction database check ran.

## Reading added — 2026-10-13

The full-text lane checked the existing complete conversion and its substantive summary. The earlier import boundary records the previous narrower pass; the expanded summary reflects this review. Data/code and independent studies were not automatically reread.
