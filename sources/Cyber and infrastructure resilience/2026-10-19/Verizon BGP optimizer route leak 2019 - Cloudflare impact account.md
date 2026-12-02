---
type: source
kind: post
title: "How Verizon and a BGP Optimizer Knocked Large Parts of the Internet Offline Today"
author: ["Strickx, Tom"]
issued: 2019-06-24
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/how-verizon-and-a-bgp-optimizer-knocked-large-parts-of-the-internet-offline-today/"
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

# How Verizon and a BGP Optimizer Knocked Large Parts of the Internet Offline Today

**Provenance.** Affected operator's same-day account; read the incident and remediation sections. Exact timing is supplied by the distinct companion [[Verizon BGP optimizer route leak 2019 - technical reconstruction]].

**Who is behind it.** Cloudflare network engineering; first-hand traffic and response evidence, strongly critical of Verizon and advocating RPKI.

## Facts
- Peak impact was "about 15% of our global traffic" (What happened?). As of 2019-06-24; original Cloudflare observation. This is its own worst-point loss, not an Internet-wide percentage or event average. ^f1
- DQE generated more-specifics, Allegheny exported them to Verizon, and DQE later agreed "to stop advertising these “optimized” routes" (How it was resolved). As of the incident; first-hand remediation account. ^f2

## Views
- Cloudflare argues that max-prefix, IRR and ROV filters would have stopped these announcements. Its ROV claim depends on the leaked prefixes exceeding Cloudflare's ROA maxLength, not universal prevention of route leaks. ^v1

## Summary
The optimizer's internal routes escaped through a customer's second transit provider, attracting traffic beyond available capacity. Cloudflare reports resolving the export with DQE by telephone. The companion reconstruction gives **10:34:25–12:38:54 UTC**, **2h 4m 29s calculated**, for observed Cloudflare leaked routes; this post's 10:30 start is rounded.

## Key numbers
- Cloudflare worst-point traffic loss about 15% (f1).

## Methods and limits
Operator telemetry and response narrative; wider Amazon/Linode effects are described without a global traffic denominator. Companion timing is attributed separately.
