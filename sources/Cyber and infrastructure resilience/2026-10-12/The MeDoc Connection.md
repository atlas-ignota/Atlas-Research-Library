---
type: source
kind: post
title: "The MeDoc Connection"
author: ["Maynor, David","Olney, Matt","Younan, Yves"]
issued: 2017-07-05
publisher: "Cisco Talos"
link: "https://blog.talosintelligence.com/the-medoc-connection/"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared-provider compromise and cascading service failure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The MeDoc Connection

**Provenance.** Cisco's original supplier-side incident investigation, followed from ESET's NotPetya analysis.

**Who is behind it.** Talos worked with Cisco Advanced Services Incident Response and obtained M.E.Doc logs/code with the supplier's cooperation. Cisco sells security products.

## Facts
- Investigators report that an attacker "had stolen the credentials of an administrator at M.E.Doc" (Details; excerpt from a longer sentence), acquired root and altered update-server routing. As of 2017-07-05; original logs/forensics. ^f1
- Telemetry showed "no new organizations infected outside of this timeframe" (Details): approximately 09:12–12:31 UTC on June 27. As of 2017-07-05; original vendor observations, not a global census. ^f2

## Views
- Talos assesses destructive intent with high confidence and recommends separating Ukrainian systems from wider corporate networks (What Now?). ^v1

## Summary
Supplier logs and endpoint observations corroborate the update channel's abuse. The deployment window was short; downstream recovery need not be.

## Key numbers
- Roughly 3 hours 19 minutes of observed active infection (f2).

## Methods and limits
Investigators lacked April/May logs and the overwritten server configuration. Company-vendor cooperation is not an independent population-level audit.
