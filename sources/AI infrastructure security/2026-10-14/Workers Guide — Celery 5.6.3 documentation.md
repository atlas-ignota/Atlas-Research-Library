---
type: "source"
kind: "webpage"
title: "Workers Guide — Celery 5.6.3 documentation"
author: ["Celery Project"]
publisher: "Celery documentation"
link: "https://docs.celeryq.dev/en/stable/userguide/workers.html"
accessed: "2026-10-14"
tier: 3
areas: ["AI infrastructure security","AI security and control"]
topics: ["Cloud cancellation and workload termination"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Workers Guide — Celery 5.6.3 documentation

## Provenance

Imported from `dot escher 2026-10-14/Workers Guide - Celery revocation and stop-verification boundaries.md`. Two quoted fact blocks were checked against [Celery 5.6.3 Workers Guide, undated mutable documentation, accessed 2026-10-14](https://docs.celeryq.dev/en/stable/userguide/workers.html). The importer read the cited passages.

## Who is behind it

Celery maintainer documentation describes intended worker behavior. Strong implementation authority; no deployment-conformance audit or measured failure rate is supplied.

## Facts

- Ordinary revocation "won’t terminate an already executing task" unless the terminate option is set (Commands → revoke). Original maintainer documentation, accessed 2026-10-14; termination is a separate process operation. ^f1

- If all workers restart, in-memory revoked IDs "will also vanish" (Persistent revokes). Preserving the list requires a state file. Original maintainer documentation, accessed 2026-10-14. ^f2

## Views

Celery maintainers reserve termination for administrators as a last resort (Commands → revoke), since it terminates a process that might already be executing another task. This is a design warning with direct operational implications, without a stated failure probability. ^v1
