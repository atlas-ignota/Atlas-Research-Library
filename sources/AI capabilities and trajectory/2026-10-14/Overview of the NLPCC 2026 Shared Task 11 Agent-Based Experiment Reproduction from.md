---
type: source
kind: paper
title: "Overview of the NLPCC 2026 Shared Task 11: Agent-Based Experiment Reproduction from Scientific Papers"
author: ["Hong, Hanhua","Li, Yizhi","Huy, Luu Gia","Yang, Jian","Zhou, Ming","Lin, Chenghua"]
issued: 2026-09-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.11117"
arxiv: "2609.11117"
accessed: 2026-10-14
license: "CC BY-NC-SA 4.0"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validity of AI research and scientific taste evaluations","Benchmark review verdicts and repairs","Scientific research benchmarks and reproduction"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Overview of the NLPCC 2026 Shared Task 11: Agent-Based Experiment Reproduction from Scientific Papers

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 4 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read complete main text and limitations. Shared-task organizer preprint; authors construct the benchmark and evaluator. Code and action-recorder isolation not independently tested.

## Who is behind it

Manchester/IQuest, Vietnam National University, Beihang/Langboat affiliations; shared-task organizers evaluate their benchmark and synthetic rubrics.

## Facts

- Benchmark has “150 papers”, with 15 human-annotated papers released for development; leaderboard uses the remainder. Sections 3.2/4. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Best system scores 49.64% versus Codex–GPT-5.4's 24.19%; these are “importance-weighted proportion” rubric scores, not fractions of fully reproduced papers. Section 3.3/Table 3. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Best system obtains 18.04% for execution and 17.24% for result matching: “Command Execution and Result Matching”. Table 4/Section 5.1. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- Human/model rubric scores correlate 0.93 Pearson and 0.88 Spearman; both are judged using “ChatGPT-4o-mini”. Section 4/Table 5. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors identify execution as a bottleneck and favor scalable synthetic rubrics. Moderate evidence for these submitted systems; weaker validation of rubric completeness and judge correctness. ^v1

## Summary

AgentActionBench records reading, writing and command execution and scores those traces against paper-specific weighted checklists. Its main leaderboard excludes the human-annotated development subset. Submitted systems and a Codex baseline perform better on planning and code than on execution and matching results. Generated and human-written rubric scores correlate strongly when both are assessed by the same model. That comparison validates similarity between rubric instruments, without independently validating reproduction outcomes or judge accuracy. Authors acknowledge evaluator hallucination and uneven rubric emphasis. Recorded actions add evidence, but the aggregate score is not a rate of fully reproduced papers.

## Key numbers

- 150papers;15human annotated (§3.2).
- Top49.64%,baseline24.19%weightedscore (Table3).
- Execution18.04%,matching17.24% (Table4).

## Methods and limits

- One lowcost modeljudge; syntheticrubric emphasis differs; code/recorder isolation not tested.

Draft’s additional limits: Agreement between scores under two rubrics is not agreement with independent human outcome judgments. Generated rubrics overemphasize implementation and underweight execution. Logging actual tool calls strengthens provenance but does not itself establish faithful experiments.

## Source check — 2026-10-14

- f1: verified (§3.2 Benchmark Construction; §4). 120ML/30AI4Science, human subset12+3papers; excludedfrom mainleaderboard. [Primary passage](https://arxiv.org/html/2609.11117v1).
- f2: verified (§3.3;Table3). 49.64%topteam,24.19%baseline measure passedrubricweight, not fullyreproducedpapers. [Primary passage](https://arxiv.org/html/2609.11117v1).
- f3: verified (§5.1;Table4). Topteam CE18.04/RM17.24 are percent of categorymax. [Primary passage](https://arxiv.org/html/2609.11117v1).
- f4: verified (§4;Table5). Both rubric versions scoredby sameLLM; Pearson.93/Spearman.88 compare rubric-derived scores, not independent human outcome judgements. [Primary passage](https://arxiv.org/html/2609.11117v1).

- Preserve distinction between human-written rubric and human judgement of outcomes; f4 correlation does not establish latter.

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2609.11117).
- [Source edition / access route](https://arxiv.org/html/2609.11117v1).
