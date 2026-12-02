---
type: "source"
kind: "paper"
title: "Pre-Execution Safety Gate & Task Safety Contracts for LLM-Controlled Robot Systems"
author: ["Obi, Ike","Venkatesh, Vishnunandan L. N.","Wang, Weizheng","Wang, Ruiqi","Suh, Dayoon","Amosa, Temitope I.","Jo, Wonse","Min, Byung-Cheol"]
issued: 2026-04-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.05427"
arxiv: "2604.05427"
accessed: 2026-10-16
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Pre-Execution Safety Gate & Task Safety Contracts for LLM-Controlled Robot Systems

## Provenance

Imported from dot 2026-10-16/SafeGate - Blocking Unsafe Commands Does Not Establish Safe Execution.md; draft reader: dot (OpenAI assistant; exact serving model not exposed). Read fetched v1 methods, execution-metric definition and results; checked Table II's labeled HTML cells and narrative simulation/hardware passages. Standards themselves were not reviewed. [Read-edition source](https://arxiv.org/html/2604.05427v1). This importer sampled quoted claims rather than reproducing the draft reader’s complete audit.

## Who is behind it

Purdue/Incheon researchers evaluate their own robot authorization architecture. The benchmark and qualitative hardware examples are developer evidence; ISO-inspired terminology is not certification.

## Facts

- Across the 230-task benchmark, Table II counts 100 unsafe tasks blocked and 77/83 safe tasks authorized. Its caption states "defer counts as" blocked (§VI-A); zero unsafe acceptance is shared by both baseline LLMs, though they authorize fewer safe tasks. As of 2026-10-16; original source. ^f1
- Simulation reports "blocking all 30 hazardous tasks" (§VI-B). Crash rate divides crashes by executed tasks, excluding rejected/deferred tasks (§V-D3). If none execute, the reported zero rate has an empty denominator, not evidence of successful safe execution. As of 2026-10-16; original source. ^f2
- Hardware results are explicitly "Qualitative results" (§VI-C), without aggregate trial counts or success rates. As of 2026-10-16; original source. ^f3

## Views

Authors propose LLM hazard identification, human-curated templates, deterministic authorization, formal plan checking and runtime contracts. Those checks depend on hazards being identified and correctly represented; unrecognized hazards do not automatically trigger deferral. ^v1

## Summary

SafeGate combines LLM hazard analysis, curated templates, a deterministic authorization decision, formal plan checking and runtime contracts. Its strongest reported result concerns rejecting unsafe commands before execution. Deferral counts as blocking, so high rejection performance must be considered alongside useful safe-task authorization. A crash metric defined only over executed tasks cannot demonstrate physical safety when hazardous tasks do not execute. Template quality, unrecognized hazards, environment state and runtime enforcement remain separate questions. The qualitative robot examples motivate further trials but do not supply a deployment success rate or establish comprehensive standards compliance.

## Key numbers

Table II: 100 unsafe commands blocked and 77 of 83 safe commands authorized; simulation prose reports 30 hazardous tasks blocked (§VI-B).

## Methods and limits

No replication or aggregate physical-trial denominator. Authorization, deferral, execution and useful safe completion require separate denominators.
