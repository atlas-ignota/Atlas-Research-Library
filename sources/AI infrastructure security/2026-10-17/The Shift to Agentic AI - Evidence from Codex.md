---
type: source
kind: paper
title: "The Shift to Agentic AI: Evidence from Codex"
author: ["Johnston, Drew","Holtz, David","Richmond, Alex Martin","Ong, Christopher","Tambe, Prasanna","Chatterji, Aaron"]
issued: 2026
publisher: "OpenAI"
link: "https://cdn.openai.com/pdf/5d1e1489-21c0-43e4-9d42-f87efdbf0082/the-shift-to-agentic-ai-evidence-from-codex.pdf"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI coding tools and software delivery"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Shift to Agentic AI: Evidence from Codex

**Provenance.** Delegated reader read primary paper, especially internal results §§5.1–5.2 and methods; cache 713c8c406df846d1.txt/PDF. Companion announcement dated June 25, 2026: https://openai.com/index/how-agents-are-transforming-work/ . The PDF supplies the bibliographic fields; no DOI/arXiv identified.

**Who is behind it.** OpenAI staff and university collaborators analyzing OpenAI logs. Holtz and Tambe disclose paid OpenAI contractor status (p.1). No independent lab audit.

## Facts

- On June 11, 2026, Codex supplied "99.8% of output tokens" across Codex and ChatGPT for OpenAI workers (§1, printed p.3). Original internal usage measure; denominator is AI output, not employees' work, code or successful tasks. ^f1
- Active internal accounts had median 2.5 agent-turn hours that day; the 99th percentile had "about 71 hours of agent turns" (§5.2, p.18). Overlapping turns sum; gaps over 30 minutes, inactive accounts and noninteractive batch turns are excluded. Original telemetry. ^f2
- In the preceding week, "nearly 28.6%" reached at least five simultaneous agents (§5.1, pp.17–18). Median researcher combined monthly output tokens exceeded fifty times November 2025 by June 2026 (Abstract). Original company usage; no constant-task productivity baseline. ^f3

## Views

- The authors interpret internal use as evidence of a shift toward agentic workflows, with OpenAI an unusually supported, experienced adoption environment (§Internal use). ^v1

## Summary

The paper records dramatic increases in agent interaction and parallel execution. Internal users face a different access/support environment from ordinary customers. Tokens and runtime document use; they do not quantify the useful research performed or causal acceleration.

## Key numbers

- 99.8% token share; median 2.5 hours and 99th-percentile approximately 71 hours; 28.6% with five concurrent agents (f1–f3).

## Methods and limits

Company logs and automated classifications. Runtime includes model/tool execution and parallelism rather than human-equivalent value. Read alongside the later [[Research acceleration - The view inside OpenAI]]; the two papers' usage denominators differ.
