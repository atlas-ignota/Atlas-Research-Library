---
type: "source"
kind: "paper"
title: "Monitor-Validity Failures: LLM Safety Evidence Paths at Evolving Framework Boundaries"
author:
  - "Liao, Junchi"
issued: "2026-10-16"
publisher: "arXiv"
arxiv: "2610.23362"
link: "http://arxiv.org/abs/2610.23362"
license: "arXiv perpetual non-exclusive"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://arxiv.org/html/2610.23362v1"
written-by: "gpt-6"
---

# Monitor-Validity Failures: LLM Safety Evidence Paths at Evolving Framework Boundaries

## Provenance
A dot draft imported after checking two factual blocks against the original source in this session. Read edition: arXiv:2610.23362v1. Source artifacts and independent replication were not audited.

## Who is behind it
The author reconstructs public framework repairs and evaluates a convenience-selected case corpus; these are repair contrasts, not 18 observed production incidents or a prevalence sample.

## Facts
- The corpus has 18 parent/fixed repair cases: nine established-boundary, eight new-surface and one boundary-only. Fourteen reach enforcement, split into seven native actions, six configured boundaries and one synthetic-consumer consequence. Exact excerpt: "seven native actions" (Table2;Table4 caption;RQ3). As of 2026-11-05. Original source findings/account. ^f1
- Ordinary functional checks pass in five representative cases; NeMo and Haystack require decision assertions because evidence visibility alone does not establish the intended action. Exact excerpt: "Visibility alone is insufficient" (RQ4, validation paragraph). As of 2026-11-05. Original source findings/account. ^f2

## Views
- Liao, Junchi: Junchi Liao argues that a complete canary contract must combine payload placement, monitor visibility and decisions at the affected action boundary. (RQ4 validation paragraph). ^v1

## Summary
The paper reconstructs framework repair cases in which safety evidence is hidden from a monitor or a positive finding fails to reach enforcement. Eighteen confirmed cases across 11 framework projects receive parent-versus-fixed canary comparisons; fourteen reach an enforcement boundary, split between native actions, configured boundaries and a synthetic consequence. Ordinary functional checks can pass even when the tested safety contract fails. Some cases require both visibility checks and assertions about the resulting decision, because recognizing evidence does not ensure action is blocked or rewritten. The selected corpus is not a prevalence estimate or 18 deployed incidents. It establishes failing-parent/repaired-child differences, not a full working-to-failing-to-repaired history. Convenience selection, isolated logic and configured-consumer cases limit production inference, while prospective auditing provides only a small additional confirmation.

## Key numbers
- The corpus has 18 parent/fixed repair cases: nine established-boundary, eight new-surface and one boundary-only. Fourteen reach enforcement, split into seven native actions, six configured boundaries and one synthetic-consumer consequence.

## Methods and limits
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## Reproduction status
No document-specific redistribution prohibition established in the inspected edition. ArXiv non-exclusive licensing alone is not a prohibition under the user instructions; wanted is appropriate for deferred fulltext.
