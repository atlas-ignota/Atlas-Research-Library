---
type: source
kind: report
title: "Root Cause Analysis - Cloudflare Outage - November 18, 2025"
author: ["Blue Triangle"]
publisher: "Blue Triangle Help Center"
link: "https://help.bluetriangle.com/help-center/root-cause-analysis-cloudflare-outage-november-18-2025"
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

# Root Cause Analysis - Cloudflare Outage - November 18, 2025

**Provenance.** Customer's original help-center RCA, found through failover search; valid fetch-source text read. The page gives event dates, not a publication date.

**Who is behind it.** Blue Triangle sells digital-experience monitoring and describes its own recovery. Commercial incentive favors presenting its disaster recovery as effective; no raw traffic series supplied.

## Facts
- Portal access/data collection degraded, then incoming traffic stopped; the DR action "immediately restored most data collection and reporting functionality" (Summary). As of 2025-11-18; original customer account. ^f1
- Engineering rerouted traffic "to Fastly CDN services" (Resolution). As of 2025-11-18; original, an actual provider switch. ^f2

## Views
- Blue Triangle plans automated rerouting to shorten future recovery; this was a future measure, not the mechanism demonstrated here (Prevention Strategy). ^v1

## Summary
An existing alternate-CDN plan restored primary functions before full Cloudflare recovery. The customer distinguishes partial degradation, total failure, DR restoration and later failback. This is stronger evidence than owning a second provider, although it does not establish automatic switching.

## Key numbers
- EST: degradation 06:30; total outage 08:10; DR activation/restoration 09:00; full restoration 09:30; DR reverted 12:30 (Impact; Summary).
- Calculated intervals: 50 minutes from total failure to primary-function recovery, 150 minutes from first degradation.

## Methods and limits
Self-reported timestamps; no recovered request rate, user denominator, lost-data count or concurrent alternate-CDN demand. Monitoring/reporting continuity does not establish essential-sector survival.
