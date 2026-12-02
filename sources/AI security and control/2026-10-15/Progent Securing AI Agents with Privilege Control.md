---
type: "source"
kind: "paper"
title: "Progent: Securing AI Agents with Privilege Control"
author: ["Shi, Tianneng","He, Jingxuan","Wang, Zhun","Li, Hongwei","Wu, Linyu","Guo, Wenbo","Song, Dawn"]
issued: "2025-04-16"
publisher: "arXiv"
link: "http://arxiv.org/abs/2504.11703"
doi: "10.48550/arXiv.2504.11703"
arxiv: "2504.11703"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Progent: Securing AI Agents with Privilege Control

## Provenance

Imported from `dot escher 2026-10-15/Progent - Tool Gates and Approved Expansion Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Berkeley/UCSB/NUS researchers evaluate their own implementation; publication incentives, not independent operational validation.

## Facts

- JSON-Schema gating and Z3 policy comparison enforce narrowing “between approved expansions” (§§4.3,6–7). As of 2025-04-16; original source statement. ^c2imp20261015-89-f1

- GPT-4o with automatic expansion approval reduces AgentDojo attack success from 39.9% to “1.0%”; benign-task success changes 79.4→76.3% without attacks and 54.0→61.3% under attacks (§8.1; Figure 3, PDF p.9). As of 2025-04-16; original source statement. ^c2imp20261015-89-f2

## Views

Authors advocate defense-in-depth (§11). Library inference: update confinement does not certify initial-policy safety, complete tool coverage or cessation. ^c2imp20261015-89-v1

## Summary

Progent restricts tool calls and compares policy changes so that authority narrows between approved expansions. Approval of an expansion is therefore part of the security boundary. The benchmark reduction in attack success is evidence under the evaluated policy and approval setup; it is not a claim that agent authority can never grow. Utility, automatic approvals and tools outside the mediated interface should remain visible in any deployment assessment.

## Key numbers

- JSON-Schema gating and Z3 policy comparison enforce narrowing “between approved expansions” (§§4.3,6–7). As of 2025-04-16; original source statement.

- GPT-4o with automatic expansion approval reduces AgentDojo attack success from 39.9% to “1.0%”; benign-task success changes 79.4→76.3% without attacks and 54.0→61.3% under attacks (§8.1; Figure 3, PDF p.9). As of 2025-04-16; original source statement.

## Methods and limits

Local sandbox benchmarks, not production incidents. Two preference attacks excluded; one Slack task manually rescored to distinguish blocked attempts from successful execution (Appendices B,D). Evaluated task/attack totals and repeated-run counts unspecified in inspected text. Benign user and unmodified agent internals assumed; within-privilege and text-output attacks remain outside scope (§3.2).

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://arxiv.org/html/2504.11703v3
