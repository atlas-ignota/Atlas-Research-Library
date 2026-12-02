---
type: "source"
kind: "paper"
title: "Nexus: An Execution Fabric for AI Agents Across Cloud, Edge, and Devices"
author:
  - "Chang, Cary"
  - "Zhou, Jialin"
issued: "2026-10-05"
publisher: "arXiv"
arxiv: "2610.05709"
report-number: "NX-SYS-2026-001"
link: "http://arxiv.org/abs/2610.05709"
license: "CC BY 4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Credential revocation and delegated authority for AI agents", "Cloud cancellation and workload termination"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2610.05709v1"
written-by: "gpt-6"
---

# Nexus: An Execution Fabric for AI Agents Across Cloud, Edge, and Devices

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2610.05709v1. Source artifacts and independent replication were not audited.

## Who is behind it
Nexilume Research’s developers evaluate their own Nexus execution fabric through small controlled paired experiments; implementation and compromised-runtime behaviour were not independently tested.

## Facts
- All six revoked-grant runs finish an earlier queued read but fail before the subsequent write command is created; all six unchanged-grant controls complete. Exact excerpt: "fail before a write command is created" (Appendix C.9 Live grant revocation). As of 2026-11-05. Original source findings/account. ^f1
- All tasks obtain the persisted cancelled state, including unchecked handlers that execute all twelve stages. Exact excerpt: "All tasks reach the persisted cancelled state" (Appendix D.3 Cancellation). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Cary Chang; Jialin Zhou: Chang and Zhou explain that actual stopping depends on the handler reaching a cancellation check; the mechanism does not forcibly interrupt arbitrary code or an upstream model request. (Appendix D.3). ^v1

## Summary
Nexus is a developer-built execution fabric with authorization, reconnection and task-state mechanisms. Controlled live-revocation experiments remove workspace grants while a read is queued: all six revoked runs finish the earlier authorized read but fail before a later write command is created, while unchanged-grant controls complete. A separate cancellation experiment compares cooperative handlers that poll before appending with unchecked handlers that continue. All tasks eventually have a persisted cancelled state, including handlers that execute every stage. The results therefore separate future-dispatch denial, stored task status and actual execution stopping. They do not show forcible interruption of arbitrary code, reversal of completed reads or compromised-runtime containment. Developer-run schedules, small paired samples and omitted healthy-path polling overhead constrain operational reliability and performance inference.

## Key numbers
- No additional quantitative estimate is recorded beyond the checked Facts.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
No document-specific redistribution prohibition established in the inspected edition. ArXiv non-exclusive licensing alone is not a prohibition under the user instructions; wanted is appropriate for deferred fulltext.
