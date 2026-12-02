---
type: "source"
kind: "paper"
title: "Securing AI Agents with Information-Flow Control"
author: ["Costa, Manuel","Köpf, Boris","Kolluri, Aashish","Paverd, Andrew","Russinovich, Mark","Salem, Ahmed","Tople, Shruti","Wutschitz, Lukas","Zanella-Béguelin, Santiago"]
issued: "2025-05-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.23643"
doi: "10.48550/arXiv.2505.23643"
arxiv: "2505.23643"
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

# Securing AI Agents with Information-Flow Control

## Provenance

Imported from `dot escher 2026-10-15/Fides - Information-Flow Gates and Policy Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Microsoft authors supply formal-methods and implementation expertise, but evaluate their own system: institutional/publication incentives, not independent validation.

## Facts

- Fides propagates labels, hides selected data and gates tool calls; correct labeling depends on “trusted wrappers” (§§4.1–5,7.1). As of 2025-05-29; original source statement. ^c2imp20261015-36-f1

- GPT-4o/Fides reports “1 (0)” successful injections with checks versus 24 (23) without. Parentheses exclude two injection-task definitions: final-text manipulation and a policy-permitted calendar effect (§8.1, Table 1). As of 2025-05-29; original source statement. ^c2imp20261015-36-f2

## Views

Authors advocate secure expressiveness (§10). Library inference: deterministic enforcement establishes policy compliance, not policy completeness or universal harmlessness. ^c2imp20261015-36-v1

## Summary

Fides propagates information-flow labels and applies policies to tool calls. Correct labeling relies on trusted wrappers around untrusted tools. The injection comparison also changes when final-response manipulation and policy-permitted effects are excluded from the success definition. Both the trust boundary and the outcome definition therefore belong beside any headline attack count. The mechanism supplies a specific external control, rather than evidence of unrestricted containment.

## Key numbers

- Fides propagates labels, hides selected data and gates tool calls; correct labeling depends on “trusted wrappers” (§§4.1–5,7.1). As of 2025-05-29; original source statement.

- GPT-4o/Fides reports “1 (0)” successful injections with checks versus 24 (23) without. Parentheses exclude two injection-task definitions: final-text manipulation and a policy-permitted calendar effect (§8.1, Table 1). As of 2025-05-29; original source statement.

## Methods and limits

AgentDojo simulation: 97 user tasks, 35 injection tasks, 949 attack cases, five models; authors state five-run averages (§§7–8). Count aggregation/rounding remains unclear: do not convert to raw ASR. Configuration is trusted (§2.1); code/deployments uninspected.

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://arxiv.org/html/2505.23643v2
