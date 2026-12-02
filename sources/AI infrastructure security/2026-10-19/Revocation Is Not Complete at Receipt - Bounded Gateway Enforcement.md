---
type: "source"
kind: "paper"
title: "Revocation Is Not Complete at Receipt: An Executable Outcome Contract for Distributed Agent-Tool Gateways"
author: ["Liu, Lifei","Yu, Haoran","Zhang, Danping"]
issued: "2026-10-11"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.15991"
doi: "10.48550/arXiv.2610.15991"
arxiv: "2610.15991"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Revocation Is Not Complete at Receipt: An Executable Outcome Contract for Distributed Agent-Tool Gateways

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Revocation Is Not Complete at Receipt - Bounded Gateway Enforcement.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: arXiv v1, 2026-10-11. The initial prescribed bibliography lookup failed with HTTP 429/503; a serial retry later in this run succeeded.

**Who is behind it.** Liu and Yu identify as Independent Researcher, Seattle; Zhang as Nanchang Hangkong University. Authors propose/test their own contract and adapters.

## Facts

- Each main 16-host execution uses exactly 30 paired blocks. Exact excerpt: "Exactly 30 blocks are run with no adaptive stop" (3.4 Blocking, Phases, and Outcomes). As of 2026-10-11 v1. Original author experiment; Table 2 caption separately confirms 30 paired blocks per execution. ^f1
- The 49.78% is conditional on frozen topology and is not an incident rate. Exact excerpt: "The 49.78% value should not be read as an incident rate" (4.1, paragraph after Table 2 discussion). As of 2026-10-11 v1. Original author limit on interpretation. ^f2

## Views

- Liu, Yu and Zhang argue that receiving a revocation notice is not the same endpoint as preventing later effects. They explicitly reject treating their experimental percentage as an incident rate (§4.1). ^v1

## Summary

The paper proposes an executable outcome contract for distributed agent-tool gateways and tests behavior around revocation in paired experimental blocks. Its design fixes the number of blocks rather than adaptively stopping on favorable results. The authors distinguish notice receipt, subsequent calls and actual side effects, with prose-confirmed cases in which late effects remain possible under selected configurations. The prominent percentage is conditional on a frozen experimental topology and must not be generalized to production prevalence. The claimed separately provisioned reproduction remains work by the same authors, and the gateways, adapters and receivers were self-authored. This import did not execute the artifacts, audit signed receipts or reproduce closed-loop tests. The source bears directly on defining a meaningful revocation endpoint, but it supplies neither fleet-wide incident statistics nor evidence of universal cross-provider workload cessation.

## Key numbers

- Each main 16-host execution uses exactly 30 paired blocks. (see [[#^f1]]).
- The 49.78% is conditional on frozen topology and is not an incident rate. (see [[#^f2]]).

## Methods and limits

Read title/byline/license, abstract, monitor boundary, study design, main-results and closed-loop result prose, limitations. No artifact execution, figure or underlying receipts audit.

## Source and versions

- https://arxiv.org/html/2610.15991v1
