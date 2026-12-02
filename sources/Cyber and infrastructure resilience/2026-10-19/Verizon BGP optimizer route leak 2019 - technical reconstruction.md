---
type: source
kind: post
title: "The deep-dive into how Verizon and a BGP Optimizer Knocked Large Parts of the Internet Offline Monday"
author: ["Levy, Martin J"]
issued: 2019-06-26
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/the-deep-dive-into-how-verizon-and-a-bgp-optimizer-knocked-large-parts-of-the-internet-offline-monday/"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["BGP routing security and RPKI deployment"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The deep-dive into how Verizon and a BGP Optimizer Knocked Large Parts of the Internet Offline Monday

**Provenance.** Separate technical follow-up to [[Verizon BGP optimizer route leak 2019 - Cloudflare impact account]]. Read the RIPEstat method, timings, AS-path and IPv6 sections.

**Who is behind it.** Cloudflare engineering; affected-party reconstruction with reproducible public routing queries, advocating better filtering.

## Facts
- Observed Cloudflare leakage "started at 10:34:25 UTC" and "ended at 12:38:54 UTC" on 2019-06-24 (Timing of the route leak). As of the incident; original reconstruction. Duration **2h 4m 29s, calculated**. Both endpoints also appear together for 104.25.144.0/21. ^f1
- "IPv6 was stable during this route leak" (IPv6? Where is the IPv6 route leak?). As of the incident; original operator observation. The leaked routes analyzed here were IPv4. ^f2

## Views
- Levy recommends customer AS-path filtering and ROV, while presenting ASPA as emerging work in 2019; that historical description does not establish its 2026 deployment. ^v1

## Summary
The analysis extracts a full day's RIPEstat announcements for Cloudflare AS13335 and follows the optimizer-generated routes through Allegheny and Verizon. It pairs route visibility with operator bandwidth graphs. The companion post measures peak Cloudflare traffic loss; this work supplies a more precise routing interval.

## Key numbers
- 10:34:25–12:38:54 UTC; calculated duration 2h 4m 29s (f1).

## Methods and limits
Restricted to Cloudflare routes; RIPEstat lacks a complete Verizon view. The approximately 2,400 affected-AS estimate repeats Andree Toonk's tweet, not a measured Internet traffic fraction. No table-derived total was reconstructed.
