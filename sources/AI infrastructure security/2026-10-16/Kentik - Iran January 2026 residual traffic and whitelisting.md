---
type: source
kind: post
title: "From Stealth Blackout to Whitelisting: Inside the Iranian Shutdown"
author: ["Madory, Doug"]
issued: 2026-01-21
publisher: "Kentik"
link: "https://www.kentik.com/blog/from-stealth-blackout-to-whitelisting-inside-the-iranian-shutdown/"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# From Stealth Blackout to Whitelisting: Inside the Iranian Shutdown

**Provenance.** Read fetched Kentik analysis. Found through citations in 2026 academic papers.

**Who is behind it.** Kentik's director of internet analysis, using original aggregate NetFlow and routing intelligence. Vendor sample and advocacy conclusions require separate treatment.

## Facts
- January 8, 2026 traffic decline began 16:30 UTC and nearly ceased 18:45; withdrawal of IPv6 routes began 11:42 UTC (January 8 section). Original telemetry; observed rollout took over two hours, not measured time after an order. Source wording: "over two hours". ^f1
- Despite lost TIC adjacencies, most IPv4 routes remained globally visible (same section). Original routing plus cited IODA; does not prove packet delivery. Source wording: "vast majority". ^f2
- Universities briefly recovered through AS6736 January 9; a daily traffic pattern to TIC AS49666 appeared January 13 (Limited connectivity). Original observations, without a quantified connected-user share. Source wording: "January 13". ^f3

## Views
- Madory calls new AS49666 traffic "likely proxied traffic from whitelisted individuals or services". Purpose/exemption is an inference, not verified subscriber membership. ^v1

## Summary
Traffic and route changes tell different stories; a small surviving stream supports selective-access hypotheses.

## Key numbers
- 16:30–18:45 UTC is measured onset-to-near-cessation (f1).

## Methods and limits
Aggregate flow sample, not all traffic; no domestic-NIN or satellite census. Source's local-time gloss is inconsistent with Iran's UTC+03:30, so this note retains UTC. IPv6 under 1% here concerns inbound bits/sec, unlike Cloudflare's human-request share.
