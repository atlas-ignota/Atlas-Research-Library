---
type: source
kind: post
title: "What can be learned from recent BGP hijacks targeting cryptocurrency services?"
author: ["Madory, Doug"]
issued: 2022-09-22
publisher: "Kentik Blog"
link: "https://www.kentik.com/blog/bgp-hijacks-targeting-cryptocurrency-services/"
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

# What can be learned from recent BGP hijacks targeting cryptocurrency services?

**Provenance.** Kentik's BGP analysis of the August 17, 2022 Celer Bridge hijack. Read its event visualization and ROV explanation; it also cites [Coinbase's application investigation](https://www.coinbase.com/blog/celer-bridge-incident-analysis), whose helper fetch returned 403.

**Who is behind it.** Doug Madory, Kentik's Director of Internet Analysis. First-hand routing observations combined with Coinbase's loss account; Kentik sells the monitoring it recommends.

## Facts
- Kentik saw the forged /24 "at 19:39 UTC", with final withdrawal "at 22:07 UTC" (The Attack Against Celer Bridge). As of 2022-08-17; original visualization. **148-minute elapsed episode, calculated**, with intervening withdrawals and reappearances, not continuous diversion. ^f1
- Forging Amazon origin AS14618 made the announcement "evaluated as RPKI-valid" (same section). As of the incident; original routing analysis. The targeted 44.235.216.0/24 hosted Celer infrastructure; this was not all Amazon traffic. ^f2

## Views
- Madory recommends tighter maxLength and anomaly monitoring because origin-only validation does not authenticate the path. ^v1

## Summary
The attack impersonated Amazon-hosted Celer infrastructure. It illustrates a determined forged-origin attack surviving ROV, unlike the invalid more-specifics in the 2019 Cloudflare leak.

## Key numbers
- Elapsed Kentik episode 148 minutes (f1); about $235,000 loss repeats Coinbase, not Kentik telemetry.

## Methods and limits
Different observers' withdrawal endpoints must remain attributed. This run does not verify the Coinbase loss cohort independently.

## Full-text availability
Unavailable: plain "All rights reserved" and no reuse licence. The footer states "Copyright © 2026 Kentik. All rights reserved."
