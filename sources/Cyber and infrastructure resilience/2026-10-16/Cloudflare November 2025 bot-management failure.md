---
type: source
kind: post
title: "Cloudflare outage on November 18, 2025"
author: ["Prince, Matthew"]
issued: 2025-11-18
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/18-november-2025-outage/"
accessed: 2026-10-16
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Cloudflare outage on November 18, 2025

**Provenance.** Original provider postmortem found by incident-date search; valid fetch-source text read. Full text was not reproduced; see the dated reproduction check below.

**Who is behind it.** Cloudflare's CEO describes his own network's failure. This is authoritative operational attribution, with an interest in restoring customer trust; not an independent audit.

## Facts
- A ClickHouse permissions change exposed extra schema rows to a query without a database-name filter; the resulting "larger-than-expected feature file" propagated globally and exceeded the proxy's feature limit (opening; Query behaviour change; Memory preallocation). As of 2025-11-18; original provider account. ^f1
- CDN/security, KV, Turnstile, dashboard login and new Access authentication failed; "Any existing Access sessions were unaffected." (The outage, product table). As of 2025-11-18; original. ^f2
- The coincident status-page failure was on infrastructure "hosted completely off Cloudflare’s infrastructure" (How Cloudflare processes requests). As of 2025-11-18; original attribution, not a dependency claim. ^f3

## Views
- Prince proposes validated internal configuration, kill switches and bounded error reporting; efficacy is unmeasured (Remediation). ^v1

## Summary
A global configuration path defeated geographic diversity. FL2 returned errors; legacy FL assigned zero bot scores, affecting blocking rules. A KV proxy bypass reduced downstream errors. Restoring traffic then overloaded dashboard login.

## Key numbers
- Feature cap 200; usual features approximately 60 (Memory preallocation).
- UTC: failures 11:20; core traffic largely normal 14:30; all systems normal 17:06 (opening). These are different recovery endpoints.

## Methods and limits
Provider chronology and product mapping; no customer survival denominator or external failover measurement. See [[Blue Triangle November 2025 Fastly failover]] for customer evidence.
