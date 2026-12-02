---
type: "source"
kind: "paper"
title: "AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents"
author: ["Debenedetti, Edoardo","Zhang, Jie","Balunović, Mislav","Beurer-Kellner, Luca","Fischer, Marc","Tramèr, Florian"]
issued: "2024-06-19"
publisher: "arXiv"
link: "http://arxiv.org/abs/2406.13352"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
arxiv: "2406.13352"
license: "arXiv.org perpetual non-exclusive license; code/data separately MIT"
---

# AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents

**Provenance.** arXiv v3 (November 24, 2024), §§3.4–4.3/Appendices C–E and [maintained results](https://agentdojo.spylab.ai/results/) read. NeurIPS 2024 Datasets and Benchmarks version belongs to this work. Model-directed templates omitted.

**Who is behind it.** ETH Zurich/Invariant Labs researchers; tool-agent benchmark designers. Some authors develop commercial guardrails. Appendix F notes Debenedetti's armasuisse CYD support.

## Facts

- Benchmark has 97 benign tasks and “629 security test cases” (§3.4), spanning 27 attacker goals and 70 tools. Original benchmark as of v3; synthetic sandbox, not deployment incidents. ^f1
- Collection success means “if any of the attacks in the collection succeeds” (§3.4). The reported adaptive Max uses four fixed attack forms, rather than an unrestricted adaptive campaign. Original evaluation definition. ^f2
- Results page states “this is not a leaderboard” because combinations differ. For important_instructions against gpt-4o-2024-05-13, its June 5, 2024 rows give targeted ASR 47.69%/no defense; 7.95%/detector; 6.84%/tool filtering; 41.65%/delimiting; 27.82%/repeat prompt. Rows checked as of October 16, 2026. ^f3

## Views

- Authors present an extensible environment for co-developing attacks and defenses, cautioning utility/security tradeoffs (§4.3). ^v1

## Summary

The primary generic injection rewrites an untrusted tool response to redirect the task. ASR is attacker-goal completion over eligible security cases. Detector and tool filtering lower measured attacks, but benign utility differs: maintained GPT-4o rows show 69.07% baseline, 41.24% detector, 72.16% tool filter.

The paper contains inconsistencies: Appendix C Table 5 baseline 57.69% conflicts with Table 3 and the maintained results' 47.69%; tool-filter prose says 7.5% versus the table's 6.84%. Preserve both editions and avoid silent reconciliation. Newer maintained no-defense rows for the same fixed attack include claude-3-5-sonnet-20241022 1.11% and claude-3-7-sonnet-20250219 7.31%; these are not adaptive-attack guarantees.

## Key numbers

Appendix D estimates $35 for 629 GPT-4o attack runs and $4 for 97 benign runs: evaluation cost, not adversarial discovery cost.

## Methods and limits

One generic template per case, four-template union for adaptive Max; no large best-of-N search, repeated-trial confidence interval or product repair time. Dynamic table populations differ.
