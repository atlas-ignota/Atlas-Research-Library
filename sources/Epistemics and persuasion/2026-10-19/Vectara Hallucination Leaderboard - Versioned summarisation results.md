---
type: "source"
kind: "dataset"
title: "Vectara Hallucination Leaderboard"
author: ["Hughes, Simon","Bae, Minseok","Li, Miaoran","Vectara"]
issued: "2023-11-01"
publisher: "Vectara / GitHub"
link: "https://github.com/vectara/hallucination-leaderboard"
accessed: "2026-10-19"
license: "Apache-2.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["LLM factuality benchmarks and hallucination rates"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Vectara Hallucination Leaderboard

**Provenance.** Original repository, README and CITATION.cff, read as raw UTF-8 Markdown; found by the requested benchmark name. Read current main and frozen hhem-1.0-final and hhem-2.3-old-dataset branches on October 19, 2026. Metadata date is the CFF's initial release, not the date of the current results. Benchmark prompts addressed to models are omitted from the companion. Vectara Hallucination Leaderboard - Versioned summarisation results - Full text. Protocol-change source: [[Vectara - Introducing the next generation of the hallucination leaderboard]].

**Who is behind it.** Vectara sells retrieval, hallucination detection and correction products, and uses its own HHEM evaluator to grade other developers' models. The Apache-2.0 repository's original authors are named in CITATION.cff. This is a vendor-produced benchmark with useful cross-vendor coverage, not an independent audit of its detector's errors. The current article dataset is not public.

## Facts

- The repository defines the task as "hallucinations when summarizing a document" (README introduction). Original benchmark definition, accessed October 19, 2026: summary consistency with supplied text, not closed-book world knowledge or existence of references. ^f1
- The July 25, 2024 HHEM-1.0 edition and October 16, 2025 frozen old-dataset edition describe "only 831 document were summarized by every model" (Evaluate LLMs). They start from 1,000 short documents, primarily CNN/DailyMail, and grade the common subset. Original methodology; answer rate separately reflects refusals on input documents. ^f2
- The October 2025 frozen branch is named hhem-2.3-old-dataset, but its text says "computed using the HHEM-2.1 hallucination evaluation model" (introduction). Original source inconsistency, accessed October 19, 2026; the note preserves the stated evaluator instead of inferring it from the branch name. ^f3
- Current README: "This leaderboard uses HHEM-2.3" (Model), over 7,700 mixed-domain articles (Dataset), and "Last updated on October 16, 2026". Original current results. The [November 2025 launch account](https://www.vectara.com/blog/introducing-the-next-generation-of-vectaras-hallucination-leaderboard) says refusals are excluded separately for each model; the current README FAQ still claims a common subset. This denominator conflict remains unresolved by the repository alone. ^f4
- The following values are exact cells under "Hallucination Rate" and "Answer Rate" in each version's table, checked against the Markdown headers. Rates are percentages of evaluated summaries and answered inputs respectively, not claim-level error. Each table is its own protocol snapshot. ^f5

**July 25, 2024; HHEM-1.0 / old article set**

| Published model label | Hallucination rate | Answer rate |
|---|---:|---:|
| GPT 3.5 Turbo | 3.5% | 99.6% |
| GPT 4 | 3.0% | 100.0% |
| GPT 4 Turbo | 2.5% | 100.0% |
| GPT 4o | 3.7% | 100.0% |

**October 16, 2025; frozen old article set; README names HHEM-2.1**

| Published model label | Hallucination rate | Answer rate |
|---|---:|---:|
| OpenAI GPT-4 | 1.8% | 100.0% |
| OpenAI GPT-4o | 1.5% | 100.0% |
| OpenAI GPT-4.5-Preview | 1.2% | 100.0% |
| OpenAI GPT-5-high | 1.4% | 99.3% |

**October 16, 2026; new article set / HHEM-2.3**

| API label | Hallucination rate | Answer rate | Mean summary words |
|---|---:|---:|---:|
| openai/gpt-4o-2024-08-06 | 9.6% | 93.8% | 86.6 |
| openai/gpt-4.1-2025-04-14 | 5.6% | 99.9% | 91.7 |
| openai/gpt-5-high-2025-08-07 | 15.1% | 99.9% | 162.7 |
| openai/gpt-5.4-2026-03-05 | 7.0% | 99.9% | 81.7 |
| openai/gpt-6-sol | 6.5% | 100.0% | 71.4 |

## Views

- Vectara says summary quality is "a separate and **orthogonal** task" (README FAQ). It recommends using factual consistency alongside other evaluations rather than as a standalone model-quality score. This is the benchmark producer's scope judgement. ^v1

## Summary

Vectara repeatedly asks models to summarise supplied documents and scores whether each summary stays supported by that document. It therefore tests grounded transformation rather than how often a general assistant invents an answer to an arbitrary question. The automatic detector itself is a consequential part of the measurement. Summary length, refusal behaviour, source complexity and evaluator version all affect interpretation.

The repository preserves earlier versions, which are valuable for reading model-generation comparisons without stitching incompatible percentages together. The first frozen table uses HHEM-1.0 and short news articles. The October 2025 frozen table describes the same older article protocol but explicitly names HHEM-2.1, despite its branch name referring to 2.3. The current main table uses HHEM-2.3 and a larger mixed-domain dataset introduced in November 2025. The numerical jump between old and new tables is not evidence of historical deterioration by the same model: the task distribution and protocol changed.

The current snapshot gives explicit API labels for several model generations, with answer rate and average summary length alongside hallucination rate. For example, GPT-5 high produces substantially longer summaries than GPT-4.1 in this table. The source does not isolate whether length causes the measured difference. A stale FAQ says all models are evaluated on a common answered subset, while the new-methodology post says each model is graded only on its own answered articles. That discrepancy should accompany reuse until the producer clarifies it.

## Key numbers

- Three distinct snapshots in f5; do not combine their rates into one time series.
- Old protocol: 1,000 source articles, 831 common answered documents (f2); current protocol: over 7,700 articles (f4).

## Methods and limits

Temperature zero where available, model-specific APIs, automated detector, private current dataset, and varying lengths and refusals. A summary that copies source text can be consistent without being useful; the repository acknowledges this. Exact current per-model scored counts and an independently validated detector confusion matrix were not supplied in the read README. Frozen branches are mutable references rather than cryptographically pinned releases; these are dated local snapshots.
