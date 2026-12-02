---
type: "source"
kind: "paper"
title: "Rethinking Literature Search Evaluation: Deep Research Helps, and Human Citation Lists Are Not a Ground Truth"
author: ["Sahu, Gaurav","Charlin, Laurent","Pal, Christopher"]
issued: "2026-05-28"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.29234"
arxiv: "2605.29234"
license: "CC BY 4.0"
accessed: "2026-10-20"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Scientific literature retrieval and citation verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Rethinking Literature Search Evaluation: Deep Research Helps, and Human Citation Lists Are Not a Ground Truth

**Provenance.** Imported from the October 20 Escher dot draft; checked arXiv v1 methods, result prose, Table 1 HTML cells and limitations. The same work's unversioned arXiv record and pinned HTML are linked below. Appendices contain experimental prompts addressed to AI models; treated as research data and not reproduced as instructions.

**Edition read.** [Pinned arXiv 2605.29234v1](https://arxiv.org/html/2605.29234v1).

**Who is behind it.** Mila and university researchers, with Christopher Pal also affiliated with ServiceNow Research, evaluate their own literature-search pipeline. Model-judge results are not independent human validation or replication.

## Facts

- RollingEval-Jun25 comprises 250 computer-science arXiv papers. Best recall against human bibliographies is 51.9% at 1,000 returned results: "51.9% recall" (§§3–4). The same Qwen3 embedding row reaches 9.6% recall at 20 results (Table 1); HTML column/header alignment checked. Recall of an existing reference list is not verification of support for a particular claim. As of v1, 2026-05-28; original benchmark and estimates. ^f1

- At matched list lengths, the single model judge rates 51.4% of human references versus 87.8% of Debate+Qwen3 results at least moderately relevant: "51.4% of cases" and "87.8%" (§5, Table 3). The limitations explicitly say "we do not currently model citation context"; validation against human relevance judgments remains future work. As of v1, 2026-05-28; original model-generated ratings. ^f2

- PaSa and ScholarQA receive the query paper's "abstract as input" (§4), whereas the proposed pipeline uses the full query paper (§§2–3). As of v1, 2026-05-28; original comparison conditions, which do not isolate architecture from input differences. ^f3

## Views

- Sahu, Charlin and Pal argue for complementary reference recall, topical-relevance, diversity and coauthorship diagnostics. Their claim that human bibliographies are an imperfect retrieval target follows from those metric disagreements, not from verified falsity of low-rated human citations (§§5–6). ^v1

## Summary

The paper combines a high-recall search pipeline with an evaluation critique. Bibliography expansion substantially improves recovery of known references, but the cutoff changes the practical interpretation: the best Table 1 row recovers 51.9% at a thousand results and 9.6% at twenty. A second evaluation asks a model to grade topical relevance at equal list lengths, yielding much higher ratings for selected AI results than for human references. That score ignores the citing passage, so legitimate foundations, software and contextual citations can look weakly related. The paper itself identifies absent human calibration and omitted context as limitations. Comparison inputs also differ: established baselines receive abstracts while the proposed method reads the query paper. The study thus supplies useful retrieval and measurement evidence without establishing that an AI-produced citation supports a claim, that every lower-scored human citation is inappropriate, or that one commercial deep-research tool dominates another. The comparison is best understood as a set of diagnostics on one corpus. Reference overlap rewards recovering the existing bibliography, while topical scoring rewards a different selection criterion. Neither metric tests whether a retrieved work actually supports a specific proposition in its citing passage. The authors identify human calibration as further work, rather than supplying a validated human-quality ranking in this experiment.

## Key numbers

- 250 query papers; Qwen3 embedding recall 9.6% at 20 and 51.9% at 1,000 results (Table 1). Model-judge relevance: 51.4% human versus 87.8% Debate+Qwen3 at matched list length (§5).

## Methods and limits

Single domain, arXiv-indexed references, imperfect bibliography extraction and one relevance judge. No human-labeled calibration, artifact audit or experiment replication in this import. Figure curves were not independently digitized.
