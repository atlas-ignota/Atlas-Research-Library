---
type: source
kind: report
title: "AWS US-EAST-1 Multi-Service Outage Analysis"
author: ["Cloud Looking Glass"]
issued: 2025-10-20
publisher: "Cloud Looking Glass"
link: "https://cloudlooking.glass/outages/aws-20251020.html"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AWS US-EAST-1 Multi-Service Outage Analysis

**Provenance.** Original unsigned monitoring analysis read in valid fetch-source text; analysis date printed at end. HTML rows were checked directly for service/count alignment.

**Who is behind it.** Cloud Looking Glass reports its own automated cloud tests, not AWS's internal investigation. Funding/authorship are not disclosed on this report. Cause/timeline commentary repeats AWS's live status; use the later AWS postmortem for mechanism.

## Facts
- The Bedrock row reports 1,051 failures across four model types, with error "Lock already in use" (Blast Radius; Phase 1). As of 2025-10-20; original synthetic observations. ^f1
- The error record explicitly names "the Converse operation" (Error Messages, Bedrock). Tested models were claude-3-haiku and nova-lite/micro/pro (Phase 1). As of 2025-10-20; original inference-call evidence, not all-model downtime. ^f2
- Testing used three AWS accounts, all us-east-1 AZs and "5-minute test intervals" (Methodology). Some Bedrock failures affected only one account (Account Impact). As of 2025-10-20; original methods disclosure. ^f3

## Views
- The project recommends multi-region deployment and bounded retries (Lessons); no successful failover experiment is reported. ^v1

## Summary
This is narrower direct evidence of model-API failures during the AWS incident. Synthetic account diversity did not remove regional dependence.

## Key numbers
- Bedrock failures: October 19 23:50:36–October 20 02:20:39 PDT (Phase 1; recovery table).
- 1,051 Bedrock observations within 2,397 reported failures overall. HTML alignment verified.

## Methods and limits
The report labels its aggregate control-plane failures despite including Converse calls; keep that classification inconsistency explicit. No successful-request denominator, raw data reproduction or customer task outcomes. Five-minute sampling does not establish continuous universal outage.
