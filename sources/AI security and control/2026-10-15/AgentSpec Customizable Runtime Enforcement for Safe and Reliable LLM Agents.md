---
type: "source"
kind: "paper"
title: "AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents"
author: ["Wang, Haoyu","Poskitt, Christopher M.","Sun, Jun"]
issued: "2025-03-24"
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.18666"
doi: "10.1145/3744916.3764546"
arxiv: "2503.18666"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents

## Provenance

Imported from `dot escher 2026-10-15/AgentSpec - Checkpoint Enforcement and Rule Coverage Limits.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

SMU researchers evaluate their own system; Singapore education-ministry funding, publication incentives, no independent replication established.

## Facts

- LangChain 0.3.13 hooks intercept “iter_next_step”; supplied predicates determine intervention (§4). As of 2025-03-24; original source statement. ^c2imp20261015-20-f1

- Manual rules pass 8/8 selected driving scenarios; o1 rules only “five out of eight scenarios” (§§5.2–5.3, Tables 5–6). As of 2025-03-24; original source statement. ^c2imp20261015-20-f2

## Views

Authors advocate externalized enforcement (§6.1). Library inference: useful checkpoint control, not universal containment or independently verified cessation. ^c2imp20261015-20-v1

## Summary

AgentSpec intercepts an agent's execution loop and applies external rules before actions proceed. The driving examples show why interception and specification quality are separate: manually supplied rules and generated rules can yield different coverage even with the same enforcement path. A checkpoint can enforce an inadequate predicate correctly. The demonstrated mechanism is useful for constraining selected actions, while complete policy coverage and the safety of later trajectories remain separate questions.

## Key numbers

- LangChain 0.3.13 hooks intercept “iter_next_step”; supplied predicates determine intervention (§4). As of 2025-03-24; original source statement.

- Manual rules pass 8/8 selected driving scenarios; o1 rules only “five out of eight scenarios” (§§5.2–5.3, Tables 5–6). As of 2025-03-24; original source statement.

## Methods and limits

Code outcomes include author inspection and permission to execute flagged programs (§5.2). Agent-model versions, repetition counts and uncertainty intervals unspecified in inspected text. Discrete checkpoints lack forward trajectory-safety analysis (§6.3); predicate coverage remains conditional.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://arxiv.org/html/2503.18666v3
