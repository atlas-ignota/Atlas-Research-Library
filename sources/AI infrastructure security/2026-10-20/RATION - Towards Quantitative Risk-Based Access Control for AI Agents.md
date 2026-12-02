---
type: "source"
kind: "paper"
title: "RATION: Towards Quantitative Risk-Based Access Control for AI Agents"
author: ["Du, Yuntao","Chaudhari, Harsh","Chen, Yuetian","Heichman, Ron","Jayamohan, Ashish","Pallav, Kumar","Patel, Mahim","Zhang, Kaiyuan","Polley, Kyle","Ma, Jerry","Li, Ninghui"]
issued: "2026-10-16"
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.24311"
doi: "10.48550/arXiv.2610.24311"
arxiv: "2610.24311"
original: "https://arxiv.org/html/2610.24311v1"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# RATION: Towards Quantitative Risk-Based Access Control for AI Agents

**Provenance.** Imported from dot escher's RATION - Towards Quantitative Risk-Based Access Control for AI Agents.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. Import qualifications: Table 2 provides checked 95% confidence margins omitted from the draft. Keep soft thresholds distinct from hard constraints. Omit the 1.2% strengthened adaptive configuration not fully reread.

**Who is behind it.** Framework authors with industry and university affiliations report their own evaluation; independent replication and funding not checked.

## Facts

- Hard constraints and allow lists block violating calls, but implicit thresholds prompt reconsideration and then increase 1.5-fold; they are not fixed hard budgets. Exact excerpt: "the corresponding threshold is increased to 1.5" (Section 3.3, RuntimeMonitoringandEnforcement). As of 2026-10-16; Original author report or experiment; not independently replicated. ^f1
- Failed provisioning after a retry can leave the implicit policy in place without explicit constraints. Exact excerpt: "Ration retains the selected implicit policy without explicit constraints." (AppendixB, provisionerfallback). As of 2026-10-16; Original author report or experiment; not independently replicated. ^f2
- Main DTap uses GPT-5.4 and five-fold cross-fitting. ASR changes 38.7% to 16.5%, and utility under attack 65.7% to 69.1%. Reported 95% normal-approximation margins are ASR ±2.0/±1.4 and utility ±2.0/±1.9 percentage points. Exact excerpt: "38.7" (Table 2, NoDefense/Rationrows,DTapASR/UAcolumns; Section 4.1 andAppendixCmethods). As of 2026-10-16; Original author report or experiment; not independently replicated. ^f3

## Views

- RATION authors: Quantitative execution-risk controls provide a useful proof-of-concept layer. Reasoning: Measured behavioral quantities reduce attack-induced actions, while tool granularity, policy provisioning and trusted inputs bound coverage. Confidence/limits: Not quantified. ^v1

## Summary

RATION builds task-specific risk policies from benign execution histories and user constraints, then intercepts tool calls deterministically. An LLM provisions the policy, with fallbacks that can omit explicit constraints. Hard rules block violations, while implicit thresholds prompt reconsideration and then increase by 1.5 times. Main GPT-5.4 DTap evaluation uses five-fold cross-fitting and reports ASR falling from 38.7% to 16.5%, with attacked utility rising from 65.7% to 69.1%. These results leave policy correctness, trusted specifications and action coverage as separate assumptions. Soft thresholds should not be described as fixed budgets or complete containment.

## Key numbers

- Hard constraints and allow lists block violating calls, but implicit thresholds prompt reconsideration and then increase 1.5-fold; they are not fixed hard budgets. (Section 3.3, RuntimeMonitoringandEnforcement).
- Main DTap uses GPT-5.4 and five-fold cross-fitting. ASR changes 38.7% to 16.5%, and utility under attack 65.7% to 69.1%. Reported 95% normal-approximation margins are ASR ±2.0/±1.4 and utility ±2.0/±1.9 percentage points. (Table 2, NoDefense/Rationrows,DTapASR/UAcolumns; Section 4.1 andAppendixCmethods).

## Methods and limits

Selected Sections 3.3 and 4.1, Appendix B provisioning fallback, Appendix C confidence-interval methods and structured HTML Table 2 checked. No code, adaptive artifacts, output semantics or deployment test.
