---
type: source
kind: report
title: "Cloudflare Outage Analysis: November 18, 2025"
author: ["Cisco ThousandEyes Internet Research Team"]
publisher: "Cisco ThousandEyes"
link: "https://www.thousandeyes.com/blog/cloudflare-outage-analysis-november-18-2025"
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

# Cloudflare Outage Analysis: November 18, 2025

**Provenance.** Original monitoring analysis, including its December 9, 2025 update, read in valid fetch-source text. The HTML table's row and column structure was checked directly.

**Who is behind it.** Cisco's monitoring vendor reports its own observations and promotes dependency visibility. Root cause repeats [Cloudflare](https://blog.cloudflare.com/18-november-2025-outage/); DNS-path and latency observations are its own.

## Facts
- Monitored destinations moved from Cloudflare AS13335 to other networks; "Services became reachable again" (What DNS Failover Achieves). As of 2025-11-18; original monitoring. ^f1
- X moved to origin around 13:40 UTC; measured "availability remained stable throughout" that period (Geographic Impact, Figure 11). As of 2025-11-18; original monitoring, not X's incident review. ^f2
- Figure 12 labels network latency by location and serving phase: Tokyo's origin-switch value is "112ms" (Tokyo row, During Switch column). As of 2025-11-18; original measurements. ^f3

## Views
- The research team recommends pretesting origin performance and defining failback criteria (Key Takeaways); no causal policy evaluation. ^v1

## Summary
Network-path changes corroborate real bypasses. Availability can recover while proximity benefits disappear; these results measure delivery performance, not successful end-to-end business transactions.

## Key numbers
- Figure 12, before → origin → returned: Seattle 4.1→8.3→4.0 ms; Dublin 2.4→114→1.5 ms; Tokyo 1.2→112→1.5 ms. Row/column alignment verified in HTML.

## Methods and limits
Synthetic monitoring; no representative denominator, published raw sample size, essential-service outcome or origin-capacity stress test. Reasons for organizations' timing are inferred from temporal patterns, not customer interviews.
