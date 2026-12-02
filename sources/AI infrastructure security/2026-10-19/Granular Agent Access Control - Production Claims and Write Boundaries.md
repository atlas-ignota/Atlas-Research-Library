---
type: "source"
kind: "paper"
title: "Decentralized Granular Access Control for Agentic AI Systems in Critical Infrastructure"
author: ["Malik, Arun","Jayasinghe, Deepal","Klemick, Bradley","Shah, Prachi","Talasu, Nitish","Trivedi, Vineet Tushar"]
issued: "2026-06-14"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.22611"
arxiv: "2607.22611"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Decentralized Granular Access Control for Agentic AI Systems in Critical Infrastructure

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Granular Agent Access Control - Production Claims and Write Boundaries.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: 2607.22611v1 [cs.AI], displayed June14,2026 despite July-form identifier.

**Who is behind it.** All six byline authors affiliated Microsoft Corporation. They report own architecture and unnamed major cloud-provider deployment, not independent audit.

## Facts

- Authors report eight production months, zero unauthorized writes and 47 detected escalation attempts blocked. Exact excerpt: "all 47 detected attempts blocked" (§V-B Figure7 caption; abstract and §V-A for eight-month scope). As of Report displayed2026-06-14. Original source's own reported result or documented design; not independently replicated here. ^f1
- Measurement period includes3558agent messages and1474playbook executions. Exact excerpt: "3,558 agent messages and 1,474 playbook executions" (§V-A Deployment Context). As of Eight-month measurement period. Original source's own reported result or documented design; not independently replicated here. ^f2
- Agents may write telemetry and corporate/DevOps under tool policy; platform/device writes denied. Exact excerpt: "R/W: OBO|MI*" (§III-F TableV AI Agent row). As of Displayed2026-06-14. Original source's own reported result or documented design; not independently replicated here. Alignment check: Header Telemetry / Corporate-DevOps / PlatformCore / DeviceviaProxy / DirectDevice; AI Agent row R/W,R/W,Read-write denied,Read-write denied,NOTALLOWED. Original extracted table structure unambiguous; no visual screenshot. ^f3

## Views

- The Microsoft-affiliated authors present their access-control architecture and deployment observations favorably, while acknowledging human-session, semantic-policy and multi-agent trust limitations. ^v1

## Summary

The paper reports deployment observations from an unnamed cloud provider, including blocked detected escalation attempts and a workload activity count. These are self-reported observations rather than a denominator establishing universal failure probability or detection completeness. The access matrix is also more specific than a blanket claim that every agent is read-only: some constrained telemetry and corporate-tool writes remain allowed, while direct platform/device modification is withheld. The reported daily-operation figures differ across parts of the source without a reconciled scope. The recovered bibliography and page both display a June date despite the July-form identifier; that inconsistency remains explicit. This import checked prose, access-matrix structure and limitations without inspecting raw logs, code or a version-pinned deployment. It records a concrete design and production claim with substantial verification gaps.

## Key numbers

- Authors report eight production months, zero unauthorized writes and 47 detected escalation attempts blocked. (see [[#^f1]]).
- Measurement period includes3558agent messages and1474playbook executions. (see [[#^f2]]).

## Methods and limits

Read header/abstract, deployment/security metric prose, TableV header/agent row, TableVI and limitations. No diagrams, code, raw logs or independent deployment verification.

## Source and versions

- https://arxiv.org/html/2607.22611v1
