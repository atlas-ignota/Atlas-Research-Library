---
type: source
kind: post
title: "Cloudflare outage on February 20, 2026"
author: ["Tuber, David","Trumic, Dzevad"]
issued: 2026-02-21
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/cloudflare-outage-february-20-2026/"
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

# Cloudflare outage on February 20, 2026

**Provenance.** Complete provider review read in fetch-source text, found by Code Orange follow-up search.

**Who is behind it.** Cloudflare authors describe their own routing systems, tests and remediation; no independent audit.

## Facts
- A Code Orange cleanup task passed an empty deletion flag, selecting all prefixes: “all BYOIP prefixes” (How did the incident occur?). As of 2026-02-21; original provider account. ^f1
- About 1,100 of 4,306 BYOIP prefixes were withdrawn (25% reported); some lost service bindings (customer impact): “25% of BYOIP prefixes”. Same date; provider measurements. ^f2
- Tests covered customer self-service but missed independent task execution: “coverage for this scenario” was incomplete (testing section). Same date; provider admission. ^f3
- Snapshot-based safe deployment/rollback was still being built: “not in Production today” (recovery section). Same date; explicit status. ^f4

## Views
- Authors propose typed API schemas, separated desired/operational state, snapshots and withdrawal circuit breakers (Remediation). Prospective. ^v1

## Summary
The report connects the incident directly to unfinished Code Orange work. Deleted bindings made rollback harder than simply re-advertising prefixes.

## Key numbers
- Prefix counts: f2. Opening reports 6h7m, but timeline gives 17:56–23:03 UTC; these disagree.

## Methods and limits
Provider chronology; no confirmed completion of these new repairs.
