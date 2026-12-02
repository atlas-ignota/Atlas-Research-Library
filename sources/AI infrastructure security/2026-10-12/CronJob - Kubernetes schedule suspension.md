---
type: source
kind: webpage
title: "CronJob"
author: ["Kubernetes project"]
publisher: "Kubernetes Documentation"
link: "https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Cloud cancellation and workload termination","Revoking and stopping AI agent workloads"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CronJob

**Provenance.** Official controller documentation, found while following scheduled-work continuation. Read Schedule suspension, Modifying a CronJob and Job creation. No initial publication date shown; page last-modified date is not used as issuance.

**Who is behind it.** Kubernetes project documentation; primary description of controller semantics, not an independent incident audit.

## Facts

- Schedule suspension "does not affect Jobs that the CronJob has already started" (Schedule suspension). As of 2026-10-12; original implementation documentation. ^f1
- On unsuspension without a starting deadline, missed Jobs are "scheduled immediately" (same section). As of 2026-10-12; original documentation. ^f2
- Job creation can produce "two Jobs" or no Job for a scheduled time (Job creation). As of 2026-10-12; documented scheduler limitation. ^f3

## Views

- Kubernetes recommends idempotent Jobs because scheduling is approximate (Job creation); no shutdown-performance confidence supplied. ^v1
