---
type: source
kind: post
title: "Three Case Studies on the Egyptian Disconnection"
author: ["Squarcella, Claudio"]
issued: 2011-02-15
publisher: "RIPE Labs"
link: "https://labs.ripe.net/author/csquarce/three-case-studies-on-the-egyptian-disconnection/"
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

# Three Case Studies on the Egyptian Disconnection

**Provenance.** Read fetched RIPE Labs article, found through Egypt measurement literature. Analysis by Claudio Squarcella and Maurizio Pizzonia, Compunet/Roma Tre.

**Who is behind it.** Network researchers using their own GARR observations and public routing tools; case studies rather than nationally representative traffic data.

## Facts
- Academic AS2561 appeared routed through GÉANT, but "none of the prefixes were actually reachable" from GARR by ping/traceroute (Egyptian Universities Network). Original observations, January 2011. ^f1
- TE Data AS8452 retained some routes through Telecom Italia AS6762, including rerouting during the disruption; some were "reachable through ping" February 1 (TE Data). Original routing and probes. ^f2
- AUC AS8524's website prefix shifted from RAYA to Noor after January 29: "a clear shift to Noor Data Networks" (American University in Cairo). Original BGP observation; article interprets the policy as service preservation. ^f3

## Views
- Authors use the AUC case to illustrate the resilience benefit of multihoming. ^v1

## Summary
Names specific routing exceptions that aggregate blackout accounts obscure, while demonstrating that an announced route can still fail delivery.

## Key numbers
- Three selected cases; no national surviving-network percentage.

## Methods and limits
GARR, BGPlay/iBGPlay and RIPE Resource Explainer. External reachability and route visibility must remain separate; no measurement of connected users, satellite access or an order-to-compliance interval.
