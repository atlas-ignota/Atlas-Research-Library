---
type: "source"
kind: "article"
title: "October 22 Orchestration Outage Postmortem"
author: ["Fly.io"]
issued: "2024-10-26"
publisher: "Fly.io Infra Log"
link: "https://fly.io/infra-log/2024-10-26/"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# October 22 Orchestration Outage Postmortem

**Provenance.** Imported from dot escher 2026-11-04/Fly Orchestration Outage - Restore Decisions and Dependent Recovery.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://fly.io/infra-log/2024-10-26/).

**Who is behind it.** The named organization supplies this account. This is a firsthand or vendor account with an interest in its reported outcome.

## Facts

- Timeline records corrosion snapshot restoration/reseeding complete at 23:30UTC with P99 lag under 2,000 ms. API recovery follows later; this did not itself restore all dependent services. Exact text: "P99 lag times are now under 2000ms." (Incident Timeline,2024-10-22 23:30UTC). As of 2024-10-22; Original operator account. ^f1
- Operator had a tested restore runbook but lacked higher-level decision criteria and impact expectations; author says earlier decision could potentially have saved4 hours. Exact text: "we have a tested runbook for doing so" (Forward-Looking Statements, final paragraph). As of postmortem 2024-10-26; Original operator account and counterfactual estimate, not demonstrated later improvement. ^f2

## Views

Fly.io argues that clearer restore-decision criteria and expected-impact guidance could have shortened the incident. Its estimate of time saved is counterfactual, rather than an observed retest result. ^v1

## Summary

Fly.io’s postmortem describes an orchestration incident in which certificate problems and state-update dependencies complicated recovery. A snapshot restore reduced replication lag before the dependent API service fully recovered. The operator had tested the mechanics of restoring the state service, but had not adequately specified when to choose that option or what impacts to expect. A working runbook therefore did not eliminate decision delay or downstream recovery work. The article’s clocks and duration descriptions are internally inconsistent, so this note does not derive one precise outage duration from them. Subsequent architecture separation is described as work begun, rather than completed remediation with verified results. The source is valuable primary operator testimony about the difference between executable recovery steps, decision readiness, component recovery and service recovery. Underlying logs, charts and later retests were not independently audited.

Importer assessment: executable restore steps do not establish decision readiness or full service recovery. Narrative EST times and UTC timeline entries, including a nonstandard 24:40 clock notation, are inconsistent; do not derive one precise outage duration. Architecture separation was work begun, not verified completed remediation.

## Key numbers

- P99 lag below 2,000 ms at the stated October 22 23:30 UTC timeline entry; this is not full API recovery.

## Methods and limits

Hosted page contains Infra Log as well as postmortem; note title is section title. No later remediation retest; architecture separation begun/prospective.

## Full-text handling

The converted full text is available in the library; see the dated conversion entry below.

## Full-text conversion — 2026-11-06 — codex-1 — gpt-6

Fly October 22 Orchestration Outage - Full text reproduces the [inspected edition](https://fly.io/infra-log/2024-10-26/). The substantive publisher HTML article is included with section headings. Conversion limitations and reproduction basis are recorded in Converter notes; this is a full-text handling pass, not an independent replication or a fresh review of all existing factual blocks. ^ft-c1-20261106-fly
