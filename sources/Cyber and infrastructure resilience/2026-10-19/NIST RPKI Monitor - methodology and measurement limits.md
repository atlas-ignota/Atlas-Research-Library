---
type: source
kind: webpage
title: "NIST RPKI Monitor 2.0: Methodology and User's Guide"
author: ["National Institute of Standards and Technology"]
publisher: "NIST"
link: "https://rpki-monitor.antd.nist.gov/Methodology"
accessed: 2026-10-19
license: "NIST states that these pages are public information and may be copied or redistributed with credit."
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

# NIST RPKI Monitor 2.0: Methodology and User's Guide

**Provenance.** NIST's own documentation for its routing-security monitor, found through the FCC proposal and a monitor search. Read the fetched guide, including its measurement and exclusion sections. The page gives no publication date.

**Who is behind it.** NIST's Trustworthy Networks program; the earlier monitor also received DHS support. This is a government research tool, not an operator compliance audit.

## Facts
- The monitor explicitly excludes measuring operational filtering: it "does not attempt to measure the extent of deployment" of RPKI-ROV in networks (What the monitor does not provide). As accessed 2026-10-19; original methodological statement. A valid-origin percentage here is not the percentage of networks rejecting invalid routes. ^f1
- Its global validation analysis checks "unique Prefix-Origin pairs" against RPKI using RFC 6811; table dumps come from more than twenty RouteViews collectors "every six hours" (RPKI-ROV Analysis: Global Analysis). As accessed 2026-10-19; original method. IPv4/IPv6 route-pair counts and address-space coverage are separate denominators. ^f2
- An invalid announcement may have a valid or not-found covering route; the analysis distinguishes a "same or different next-hop peer" (Coverage of Invalids). As accessed 2026-10-19; original algorithm description. This is a classification of observed route coverage, not a measured traffic-delivery guarantee. ^f3

## Views
- NIST presents the monitor as evidence for technology design and standardization, expressly warning that collector traces can contain forged attributes. It does not endorse these statistics as operational routing instructions. ^v1

## Summary
The monitor joins publicly collected BGP routes to validated RPKI authorizations and records whether each observed prefix-origin pair is valid, invalid or not found. Its dimensions include address family, RIR, time, originating network, prefix length and AS-path length. A route can be invalid through the wrong origin AS, excessive prefix length, or both. These cases need not imply malicious activity: configuration errors also generate invalids.

The guide's unusually useful extension is its analysis of invalid announcements covered by less-specific routes. NIST compares the covering and invalid routes' paths, origins and peers. Interpreting a covering route as a usable fallback is a further operational inference: it requires the relevant router to possess that route and a working forwarding path.

This is an authoritative definition of what the monitor counts, with an equally explicit exclusion: it does not identify which operational networks perform ROV filtering. Route coverage and filtering adoption require different evidence.

## Key numbers
- More than twenty collectors; four global validation snapshots per day (f2).

## Methods and limits
Public RouteViews/RIS visibility is incomplete and attributes may be forged. No numerical current dashboard value was transcribed in this run. Do not convert address-space counts into traffic shares or route-pair shares into network adoption.
