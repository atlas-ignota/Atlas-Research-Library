---
type: "source"
kind: "post"
title: "Fighting Eventual Consistency-Based Persistence - An Analysis of notyet"
author: ["Sood, Nigel"]
issued: "2026-04-08"
publisher: "Sonrai Security"
link: "https://sonraisecurity.com/blog/fighting-eventual-consistency-based-persistence-an-analysis-of-notyet/"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Fighting Eventual Consistency-Based Persistence - An Analysis of notyet

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Original Sonrai article; codex-1 unread lead. Read complete substantive HTML and author biography.

**Who is behind it.** Author helped iterate notyet, and explicitly tests his employer's own commercial Cloud Permissions Firewall.. Sood is Sonrai's Cloud Security Research Analyst; he helped harden early notyet builds and evaluates his employer's firewall.

## Facts

- Sood supplied admin-level credentials . Original report, 2026-04-08. Source text: "admin-level credentials" (Red-Blue Collaboration). source edition 2026-04-08; original documented statement; checked 2026-10-15. ^c2i-20261015-144-f1
- Principal-scoped SCP denial succeeded: their privileges are revoked . This requires an Organizations member account, excluding standalone/management accounts. Original report, 2026-04-08. Source text: "their privileges are revoked" (Service Control Policies). source edition 2026-04-08; original documented statement; checked 2026-10-15. ^c2i-20261015-144-f2

## Views

- Sood favors SCP enforcement; timing tactics "target the tool rather than the core risk itself" (§Timing-Based Tactics). This distinction merits weight beyond his commercially interested product comparison. ^c2i-20261015-144-v1

## Summary

Selected tests contrast mutable identity controls with higher-authority denial, not blanket protection against arbitrary persistence.

## Key numbers

- Sood supplied admin-level credentials . Original report, 2026-04-08. (Red-Blue Collaboration).
- Principal-scoped SCP denial succeeded: their privileges are revoked . This requires an Organizations member account, excluding standalone/management accounts. Original report, 2026-04-08. (Service Control Policies).

## Methods and limits

Self-curated, iterative testing: separate tester, not blinded independent replication. No pinned build or whole-deployment cessation measurement.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. The article visibly dates itself April 8, 2026; this supersedes the original draft’s undated labels.

## Versions and access

- https://sonraisecurity.com/blog/fighting-eventual-consistency-based-persistence-an-analysis-of-notyet/
