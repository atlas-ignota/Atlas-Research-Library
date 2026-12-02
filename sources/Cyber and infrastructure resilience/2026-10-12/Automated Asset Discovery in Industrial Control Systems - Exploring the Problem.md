---
type: source
kind: paper
title: "Automated Asset Discovery in Industrial Control Systems - Exploring the Problem"
author: ["Wedgbury, Adam", "Jones, Kevin"]
issued: 2015
publisher: "Electronic Workshops in Computing"
link: "http://dx.doi.org/10.14236/ewic/ICS2015.8"
doi: "10.14236/ewic/ics2015.8"
accessed: 2026-10-12
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["OT asset discovery and active scanning risk"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Automated Asset Discovery in Industrial Control Systems - Exploring the Problem

**Provenance.** Read §§6/8–12 in [original proceedings text hosted on ResearchGate](https://www.researchgate.net/publication/300343475_Automated_Asset_Discovery_in_Industrial_Control_Systems_-_Exploring_the_Problem), pp.73–83; followed citations from later studies. `bib` (run 2026-10-12) lists it in BCS Electronic Workshops in Computing under CC BY 4.0, with the published version open at the DOI.

**Who is behind it.** Airbus Group Innovations researchers; small demonstrative experiment emphasizing legacy-network visibility constraints.

## Facts
- PVS missed both PLCs after "24 hours" (§9–10, p.80), despite ongoing Allen-Bradley/HMI traffic. As of September 2015; original experiment. ^f1
- After ICMP pings, PVS detected them with "no further information about the PLCs" (§10, p.81). Same date; original control test. ^f2
- Switch had no "port mirroring" (§9, p.80); shared broadcast domain and no static ARP entries. Same date; original configuration. ^f3

## Views
- Authors favor passive discovery but require traffic visibility; native protocols and vendor tools merit investigation (§§6/11–12). No measured safety probability. ^v1

## Summary
The result demonstrates a collection-point blind spot, not the general failure of passive protocol inspection. Unicast process traffic may never reach a listener on an ordinary switch port. Broad conclusions about today's products would exceed this experiment. Device discovery needs a coverage denominator grounded in independent inventory.

## Key numbers
- Two PLCs; 24-hour observation (§§9–10); both found after pinging.

## Methods and limits
Single PVS setup, no mirror-port comparator. §6 repeats Peterson's unnamed PLC crash; see [[Using Cyber Security Assessment Tools on Industrial Control Systems - Peterson]] for original practitioner evidence and version caveat.
