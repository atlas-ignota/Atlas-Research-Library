---
type: source
kind: paper
title: "Analysis of country-wide internet outages caused by censorship"
author: ["Dainotti, Alberto","Squarcella, Claudio","Aben, Emile","Claffy, Kimberly C.","Chiesa, Marco","Russo, Michele","Pescapé, Antonio"]
issued: 2011-11-02
publisher: "Proceedings of the 2011 ACM SIGCOMM conference on Internet measurement conference"
link: "http://dx.doi.org/10.1145/2068816.2068818"
doi: "10.1145/2068816.2068818"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Analysis of country-wide internet outages caused by censorship

**Provenance.** Read Egypt analysis and methods in the [CAIDA-hosted IMC paper](https://www.caida.org/catalog/papers/2011_outages_censorship/outages_censorship.pdf), found from the assigned question. Bibliographic helper verified identity. Later journal version: DOI [10.1109/TNET.2013.2291244](https://doi.org/10.1109/TNET.2013.2291244), not independently read; same work, not another note. Libya findings were outside this reading's scope.

**Who is behind it.** CAIDA/UC San Diego, Roma Tre, RIPE NCC and Naples researchers; original routing, telescope and active-probing analysis. The paper anonymizes network labels; do not silently identify them from later accounts.

## Facts
- Egypt had 2,928 visible IPv4 prefixes January 27, 2011 at 20:00 UTC; at 23:30 "only 176" prefixes remain visible (§5.1.2, pp.5–6). Main withdrawal began 22:12:26, removing roughly 2,500 in 20 minutes. Original BGP analysis; 176/2,928 is approximately 6% of prefixes, not traffic or population. ^f1
- UCSD telescope packet rates dropped around January 27 22:32 UTC and resembled baseline February 2 10:00; BGP restoration started 09:29:31 and exceeded 2,500 restored prefixes by 09:56:11 (§5.1.1–2, pp.5–8). Original measurements; about 5.5 days, without an authenticated order clock. Source wording: "09:29:31 GMT". ^f2
- Ark reached responding destinations in "1% of measurements", versus 16–17% normally (§5.1.2, p.7). Original probe-success denominator, not 1% of Egyptians online. ^f3
- Alternative upstreams preserved some state-ISP reachability: ICMP/traceroute confirmed at least three prefixes February 1 09:00 UTC. EgAS7's 83 prefixes survived until January 31 20:46:48 (§5.1.2, p.7). Original observations; financial-customer explanation is reported speculation. Source wording: "20:46:48 GMT". ^f4

## Views
- Authors warn BGP sequencing cannot establish the chronology of government decisions; traffic direction and probing are needed to interpret apparent survival. ^v1

## Summary
The study reconstructs a fast main withdrawal followed by continuing tightening, surviving paths, and later restoration. A common single country-off statistic loses these stages.

## Key numbers
- 2,928 to 176 prefixes; approximately 2,500 withdrawals in 20 minutes (f1).
- Ark 1% versus 16–17% normal successful destinations (f3).

## Methods and limits
RouteViews/RIPE RIS, UCSD telescope and Ark. Geolocation, spoof filtering, scanning behavior and Ark's measurement cadence constrain inference. Routable IPv6 prefixes also remained, without equivalent user-access evidence. No full text: first-page ACM notice restricts posting, including "to post on servers", without prior permission; the notice was read directly.
