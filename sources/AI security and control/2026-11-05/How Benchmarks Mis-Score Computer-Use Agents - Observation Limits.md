---
type: "source"
kind: "paper"
title: "How Benchmarks Mis-Score Computer-Use Agents"
author:
  - "Dong, Zihan"
  - "Ma, Zhiyuan"
  - "Wang, Zekun"
  - "Li, Yunqing"
  - "Liu, Zirou"
  - "Deng, Ruixuan"
  - "Zhan, Qishi"
  - "Qian, Rui"
issued: "2026-07-30"
publisher: "arXiv"
arxiv: "2607.28367"
link: "http://arxiv.org/abs/2607.28367"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Benchmark review verdicts and repairs"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2607.28367v1"
---

# How Benchmarks Mis-Score Computer-Use Agents

## Provenance
Version 1 arXiv paper; read methods, audit results, limitations and the actual HTML Table 2 row/column cells. Found through the dot draft. No new agent runs or artifact reproduction performed in this session. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Eight authors at Georgia Tech, NC State, Lenovo AI Technology Center, UNC Chapel Hill, Marquette and Fudan. Research collaboration auditing released benchmark artifacts. The evaluators and combined labels are part of the authors' methodology, not independently established ground truth.

## Facts
- The authors audit 150 released FAIL trajectories from five benchmarks and perform no new agent runs. HTML Table 2 All row gives 122 genuine failures, 16 evaluator false negatives, seven broken tasks and five unclear cases. Exact excerpt: "We perform no new agent runs" (section 4.1 and Table 2).  As of 2026-07-30 v1. Original retrospective audit; table cells and headers checked in HTML DOM. ^f1
- Two human groups independently review 104 trajectories; 46 receive the two-LLM consensus. Human review includes every LLM disagreement, so its agreement figures describe a deliberately stressful set. Exact excerpt: "The remaining 46 rows use the two-LLM consensus" (section 4.2).  As of 2026-07-30 v1. Original audit method. ^f2
- Removing screenshots flips 12 Codex and 13 Claude verdicts, reducing detected evaluator false negatives from 14 to eight and ten to six, respectively. Exact excerpt: "removing screenshots flips 12 Codex verdicts and 13 Claude verdicts" (section 4.4, Annotation reliability and observability).  As of 2026-07-30 v1. Original observation-ablation result, not deployed monitoring. ^f3

## Views
- Dong and colleagues: Benchmark publishers should release screenshots, observations, actions, tool input/output, timestamps and state transitions alongside scores because observability affects both checker audits and failure diagnosis. Aggregate success rates hide whether the task, oracle or agent failed. (section 5, reporting recommendations). ^v1

## Summary
The paper treats a computer-use benchmark score as the output of a measurement pipeline, rather than a direct measure of capability. It distinguishes task construction, observation, scoring and reporting, then retrospectively audits 150 released failure-scored trajectories from five benchmarks. The final combined labels classify 16 as evaluator false negatives and seven as broken tasks, alongside 122 genuine failures and five unclear cases. A human/LLM annotation design covers all trajectories with two LLM judges and sends every disagreement plus a stratified agreement sample for human review; only 104 trajectories have human labels. The remaining 46 inherit LLM consensus. An ablation shows that removing screenshots changes 12 and 13 judge verdicts and substantially reduces detected evaluator false negatives. These findings support retaining visual and execution evidence when interpreting scores. The FAIL-only design does not audit erroneous PASS labels or estimate a conventional false-negative rate across all successful tasks. Small benchmark strata, incomplete model-version records and modest human–LLM agreement limit precision. Programmatic repair recommendations have not been shown to improve a shipped benchmark in this study.

## Key numbers
- The authors audit 150 released FAIL trajectories from five benchmarks and perform no new agent runs. HTML Table 2 All row gives 122 genuine failures, 16 evaluator false negatives, seven broken tasks and five unclear cases. (section 4.1 and Table 2).
- Two human groups independently review 104 trajectories; 46 receive the two-LLM consensus. Human review includes every LLM disagreement, so its agreement figures describe a deliberately stressful set. (section 4.2).
- Removing screenshots flips 12 Codex and 13 Claude verdicts, reducing detected evaluator false negatives from 14 to eight and ten to six, respectively. (section 4.4, Annotation reliability and observability).

## Methods and limits
- Retrospective public artifact audit across five benchmarks, no new runs.
- Eight calibration examples excluded from 158 initially sampled trajectories.
- FAIL-only selection; PASS errors remain open.
- Human stress sample includes all disagreements; no population agreement estimate.
- Table 2 numerical alignment confirmed from HTML rows/headers, not flattened extraction alone.

## Full-text conversion - 2026-11-06, codex-1, gpt-6

Archived How Benchmarks Mis-Score Computer-Use Agents - Observation Limits - Full text. Complete arXiv v1 HTML article, references and four appendices. This pass converts and checks the text; the existing research claims were not independently replicated. ^ft20261106c1
