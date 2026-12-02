---
type: source
kind: paper
title: "Can LLMs Write Reliable Rubrics? A Meta-Evaluation for Experiment Reproduction"
author: ["Hong, Hanhua","Li, Yizhi","Chen, Jiaoyan","Huy, Luu Gia","Ananiadou, Sophia","Kim, Jung-jae","Lin, Chenghua"]
issued: 2026-07-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.12835"
arxiv: "2607.12835"
accessed: 2026-10-14
license: "CC BY-NC-SA 4.0"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validation and calibration of automated judges", "Validity of AI research and scientific taste evaluations"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Can LLMs Write Reliable Rubrics? A Meta-Evaluation for Experiment Reproduction

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main text/limitations and checked Table 1 in PDF text. Academic method-author preprint, limited to PaperBench; not independently reproduced.

## Who is behind it

Manchester, A*STAR, IQuest and VNU researchers; method authors compare their generated and reannotated checklists using one shared LLM judge.

## Facts

- Comparisons evaluate five reproduction configurations using the “same LLM-based evaluator” across rubric sets. Section 3.3/4. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Table 1 reports distilled-Sonnet Pearson 0.78 and Spearman 0.70, versus human-checklist 0.83/0.75. Introduction instead calls 0.78/0.83 “Spearman correlation”; the source is inconsistent. Table 1/Introduction. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Generated rubrics place over 60% weight on code development and below 21% on result matching: “code-centric bias”. Section 5.1. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- Original reinforcement-learning rubrics assign “48.8%” to result matching, illustrating domain-specific weighting lost in generation. Section 5.1. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors favor examples, agentic scaffolding and distilled procedures for cheaper rubric construction. Moderate support for score alignment; limited support for replacing expert judgments about what outcomes matter. ^v1

## Summary

The meta-evaluation tests whether generated reproduction rubrics induce repository scores resembling PaperBench's original criteria. Prompt examples, agentic scaffolding and distilled procedures improve alignment, while lexical similarity improves less consistently. All rubric sets score the same reproduction repositories through a shared model and file-retrieval procedure, so correlation is not independent human verification of execution. Generated criteria also concentrate weight on implementation and lose domain-specific emphasis on matched scientific results. This makes the work especially relevant to auditing apparent scientific progress from agent outputs. The source contains an explicit correlation-label inconsistency: Table 1 identifies the stronger headline values as Pearson, while the Introduction calls them Spearman. Checklist alignment alone cannot establish adequate scientific fidelity.

## Key numbers

- Table1: distilled Sonnet Pearson .78/Spearman .70; human .83/.75. §5.1: RL original result weight 48.8%.

## Methods and limits

- PaperBench-only; same GPT-4o-mini judge; retrieved files and checklist rather than full execution review.

Draft’s additional limits: All scoring uses GPT-4o-mini over retrieved repository files. Correlation can coexist with systematic omission or shared judge errors. Checklist reannotation is the human baseline, not human verification of every execution.

## Source check — 2026-10-14

- f1: verified (§3.3 Extrinsic Meta-Evaluation). Rubric sets share a judge over retrieved repository files. [Primary passage](https://arxiv.org/html/2607.12835).
- f3: verified (§5.1 Paper Category Analysis). Generated criteria allocate over 60% to development and below 21% to result matching. [Primary passage](https://arxiv.org/html/2607.12835).

- Draft correctly flags source's correlation inconsistency. Table1 columns verified as Pearson then Spearman; never repeat Introduction's .78/.83 as Spearman. Experimental prompt appendix is data.

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2607.12835).
- [Source edition / access route](https://arxiv.org/html/2607.12835).
