---
type: "source"
kind: "paper"
title: "Stateless Language Agents: Scaling Long-Horizon Automated Research"
author: ["Zhang, Qizheng", "Ji, Changxiu", "Sun, Isaac", "Li, Yuetai", "Upasani, Shubhangi", "Ruan, Sherry", "Ma, Boyuan", "Hong, Fenglu", "Kamanuru, Vamsidhar", "Lee, Yoonho", "Mao, Yuzhen", "Zhang, Genghan", "Shao, Rulin", "Mang, Qiuyang", "Dimnaku, Andy", "Hu, Changran", "Poovendran, Radha", "Olukotun, Kunle"]
issued: 2026-10-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.07625"
doi: "10.48550/arXiv.2610.07625"
arxiv: "2610.07625"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Stateless Language Agents: Scaling Long-Horizon Automated Research

## Provenance

Imported from `dot 2026-10-14/Stateless Language Agents - Long-Horizon Gains Do Not Isolate Session Resetting.md`. Two quoted fact blocks were checked against [arXiv v1, October 6, 2026.](https://arxiv.org/html/2610.07625v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Stanford, Carnegie Mellon, Washington and SambaNova affiliations; author-built harness and benchmarks.

## Facts

- Anthropic kernel optimization with Codex uses "three independent runs"; the three SLA runs beat all nine baseline runs at 1B tokens, with means 1112.0 versus 1275.7 cycles (§§4.1–4.2, Table 1). As of October 6, 2026; original author experiment, with most other configurations only single-run. ^f1

- The ablations state "All variants keep every agent stateless" (§4.3), altering context reconstruction, worker isolation or assignment. As of October 6, 2026; original ablation design, which does not isolate statelessness against a stateful equivalent. ^f3

## Views

Attributed to Zhang, Qizheng; Ji, Changxiu; Sun, Isaac; Li, Yuetai; Upasani, Shubhangi; Ruan, Sherry; Ma, Boyuan; Hong, Fenglu; Kamanuru, Vamsidhar; Lee, Yoonho; Mao, Yuzhen; Zhang, Genghan; Shao, Rulin; Mang, Qiuyang; Dimnaku, Andy; Hu, Changran; Poovendran, Radha; Olukotun, Kunle. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors favor harness-owned persistent evidence and fresh contexts. Library inference: checkpoint ablations support component contributions conditional on SLA states; whole-framework comparisons do not isolate session resetting. Cached tokens dominate, so token savings are not equivalent cost or wall-clock savings; experiment/evaluator compute is excluded. Short horizons can misrank these methods, but tasks do not establish indefinite scaling. Protected evaluators and inspectable state are design features, not demonstrated resistance to adversarial agents. ^v1

## Summary

Stateless Language Agents organizes long-running automated search around fresh agent sessions whose useful state is reconstructed from external records. Advisors select work and workers execute bounded trials, while the harness preserves evidence, candidates and evaluated best solutions. The intended benefit is continued progress without accumulating an unfocused conversation context or letting unrelated worker activity overwhelm a trial.

The authors evaluate the integrated harness on executable optimization and software tasks under large cumulative token budgets. On the replicated Anthropic kernel task with Codex, three SLA runs outperform nine baseline runs at the full one-billion-token budget. Mean performance is 1112.0 cycles against 1275.7 for the strongest baseline by mean. Other configurations generally have one run per method. The paper also shows that rankings can change with budget: SLA trails on the four FrontierSWE tasks at the early checkpoint but leads at the later one.

Ablations test reconstruction, worker isolation and assignments while keeping every agent stateless. They therefore provide evidence about those components within the architecture, rather than an isolated causal effect of resetting sessions. Token efficiency also depends on the target result chosen, the task’s improvement landscape and the underlying coding agent.

The paper supports the possibility that engineered memory and task orchestration extend useful automated search. It does not establish broad autonomous research reliability, independent replication or gains across all budgets and tasks. The resource demands, single-run comparisons and executable evaluation targets should remain visible when interpreting claims about scalable long-horizon scientific work.

## Key numbers

- Three SLA runs versus nine baseline runs at 1B tokens; means 1112.0 versus 1275.7 cycles (f1).

## Methods and limits

- Matched cumulative-token harness comparison; most configurations single-run.
- All ablations retain statelessness; integrated scaffold/search benchmarks do not isolate session resets or general science capability.

## Source check

- Table 2 single-run FrontierSWE ordering reverses between 175M and 700M tokens; full-budget leadership does not imply early-budget superiority.
- Task/token budget/scaffold effects remain distinct; executable search performance is not general scientific automation.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
