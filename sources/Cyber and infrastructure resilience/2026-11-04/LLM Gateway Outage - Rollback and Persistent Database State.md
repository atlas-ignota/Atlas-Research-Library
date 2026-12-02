---
type: "source"
kind: "webpage"
title: "Incident Report: LLM Gateway Outage on October 19, 2026"
author: ["LLM Gateway"]
issued: "2026-10-20"
publisher: "LLM Gateway"
link: "https://llmgateway.io/blog/incident-report-october-19-2026"
accessed: "2026-11-04"
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Incident Report: LLM Gateway Outage on October 19, 2026

**Provenance.** Imported from dot escher 2026-11-04/LLM Gateway Outage - Rollback and Persistent Database State.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://llmgateway.io/blog/incident-report-october-19-2026).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "from 18:24 to 19:12 UTC" (Introduction/Customer impact). The October 19 outage affected dashboard/API availability; cached gateway paths could continue. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "19:07 We restarted the database." (Timeline and root-cause explanation). Rolled-back API servers were up at 19:01, connections exhausted at 19:03, database restarted at 19:07, and all services healthy at 19:12. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The account distinguishes incident response from planned changes and does not provide an incident-scale corrective recovery retest. ^v1

## Summary

The provider reports a 48 minute October 19 outage: dashboard/API failure and partial gateway degradation. A routine migration needed an exclusive lock behind long-running queries; new organization-setting reads queued behind it. Startup migrations and health-triggered restarts repeated the blocked operation, while surviving database sessions consumed slots. Reverting code and starting rolled-back servers did not itself remove this database state. A database restart preceded full service recovery. Cached gateway paths could continue even when database-dependent paths failed, which also limited the old uptime check. The account distinguishes incident response from planned changes and does not provide an incident-scale corrective recovery retest.

## Methods and limits

Selected passages; no reproduction or independent operational validation.
