---
type: source
kind: report
title: "YouTube Hijacking: A RIPE NCC RIS case study"
author: ["RIPE NCC"]
issued: 2008-03-17
publisher: "RIPE NCC"
link: "https://www.ripe.net/about-us/news/youtube-hijacking-a-ripe-ncc-ris-case-study/"
accessed: 2026-10-19
license: "Research reuse permitted with attribution and unmodified material under the RIPE NCC Copyright Statement."
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["BGP routing security and RPKI deployment"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# YouTube Hijacking: A RIPE NCC RIS case study

**Provenance.** RIPE NCC's first-hand RIS reconstruction of the February 24, 2008 incident, found through incident-history searches. The current page labels itself archived; this is not a newly issued 2026 report.

**Who is behind it.** The regional registry operates the routing collectors used in this analysis. Strong control-plane evidence with explicitly limited Internet-wide visibility; it is not a packet-loss census.

## Facts
- Pakistan Telecom AS17557 began originating YouTube's 208.65.153.0/24 at "18:47 (UTC)" on 2008-02-24 (Event Timeline). PCCW AS3491 propagated it. As of the incident; original RIS account. ^f1
- PCCW withdrew the Pakistan-originated routes at "21:01 (UTC)" that day (Event Timeline). As of the incident; original RIS account. The elapsed announcement episode is **134 minutes, calculated** from f1–f2, not a measured uniform service-outage duration. ^f2
- Coverage cannot be quantified from this evidence: "it is not possible to make statements about how many sites had their traffic to YouTube hijacked." (Event Analysis). As of the incident; original methodological caveat. Other YouTube prefixes were not involved. ^f3

## Views
- RIPE NCC argues that appropriate routing filters can prevent propagation; its discussion of resource certificates describes work then under development, not present-day RPKI adoption. ^v1

## Summary
Pakistan Telecom's /24 was more specific than YouTube's /22, attracting traffic when propagated internationally. YouTube responded by announcing the same /24 at 20:07 UTC, creating competition determined by local routing policy. At 20:18 it announced two /25s, restoring the intended path where those more-specifics were accepted. An added Pakistan AS-path prepend at 20:51 further shifted preference before PCCW withdrew at 21:01.

These stages matter: early mitigation and partial restoration preceded final withdrawal. Conversely, the /25s were much less widely visible than the /24. The report therefore cannot support one globally uniform recovery timestamp. The source also distinguishes withdrawal of the offending origins from completely disconnecting Pakistan Telecom: other Pakistani origins could still transit it.

The result is a well documented example of local blocking creating an international routing incident, with a precise control-plane timeline and an unusually candid statement about unknown traffic coverage.

## Key numbers
- Announcement episode 18:47–21:01 UTC, 134 minutes calculated (f1–f2).

## Methods and limits
RIS collectors, BGPlay and a single-peer path evolution show selected BGP views. Announcement duration, service loss and number of affected sites are separate endpoints. Figure descriptions, not newly reconstructed pictures, accompany the full text.
