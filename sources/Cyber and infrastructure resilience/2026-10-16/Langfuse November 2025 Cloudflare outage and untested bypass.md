---
type: source
kind: post
title: "Incident Report for Nov 18, 2025"
author: ["Deichmann, Max"]
publisher: "Langfuse"
link: "https://langfuse.com/blog/2025-11-20-incident-report"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Incident Report for Nov 18, 2025

**Provenance.** Original incident report read in valid fetch-source text. URL contains November 20, but no displayed publication date was found; incident date is November 18.

**Who is behind it.** Langfuse's own software-service retrospective. The byline supplies Deichmann's name but not an independently checked role. Architecture and lost-data claims are self-reported.

## Facts
- Cloudflare fronted AWS load balancers in EU, US and HIPAA environments; APIs/UI failed, including ingestion/prompt management (What Happened; Architecture). As of 2025-11-18; original. Failed trace submissions were lost and "cannot be replayed" (Observability). ^f1
- Dashboard loss blocked DNS/proxy changes; on partial return, engineers declined an untested global bypass because caching/TLS effects were unknown (Mitigation). Exact anchor: "we lacked test data" (same section). As of 2025-11-18; original. ^f2
- Running applications retained prompts through "SDK-level caching"; deployments/restarts suffered downtime (Prompt Management). As of 2025-11-18; original, a working degraded-mode prerequisite. ^f3

## Views
- Deichmann defends avoiding the untested change, while proposing infrastructure and status-page diversification (Mitigation; Moving Forward); future performance unmeasured. ^v1

## Summary
Healthy regional backends shared one failing edge and recovery console. Caching preserved some running applications, while lost telemetry and restart failures remained.

## Key numbers
- UTC: detection 11:33; status publication 12:11; customer bypasses published 14:06; full recovery 14:40 (Timeline). Bypass publication is not measured customer adoption.

## Methods and limits
No customer-completion denominator or evidence that a model vendor's inference API failed. The API here is Langfuse's management/observability API.
