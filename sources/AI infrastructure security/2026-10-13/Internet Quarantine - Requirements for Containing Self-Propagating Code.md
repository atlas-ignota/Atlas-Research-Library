---
type: source
kind: paper
title: "Internet quarantine: requirements for containing self-propagating code"
author: ["Moore, D.", "Shannon, C.", "Voelker, G.M.", "Savage, S."]
issued: null
publisher: "IEEE INFOCOM 2003. Twenty-second Annual Joint Conference of the IEEE Computer and Communications Societies (IEEE Cat. No.03CH37428)"
link: "http://dx.doi.org/10.1109/INFCOM.2003.1209212"
doi: "10.1109/infcom.2003.1209212"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Autonomous replication and persistence of AI agents", "Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: proceedings-article
bib-checked: 2026-10-13
---

# Internet Quarantine: Requirements for Containing Self-Propagating Code

**Provenance.** Primary modeling paper; read [CAIDA's ten-page copy](https://www.caida.org/catalog/papers/2003_quarantine/worm-infocom03.pdf), following the lane's lead. Page references below are PDF pages.

**Who is behind it.** UC San Diego/CAIDA researchers; academic analysis, not an operational eradication trial.

## Facts

- The success target is “1% of the hosts” infected over 24 hours at the 95th-percentile simulation outcome (§IV-B, PDF p.6). As of 2003; original model. ^f1
- Ideal Code-Red containment requires “less than 20 minutes” for blacklisting or “less than 2 hours” for content filtering (same section). As of 2003; original simulations. ^f2
- Top-100-ISP filtering covers “99.7%” of paths, yet at 100 probes/second the minimum infection is “18%” (§V-D, PDF p.9). As of 2003; original simulations. ^f3

## Views

- Moore and colleagues recommend automated response and extensive ISP cooperation (§VI); model-based recommendation, without deployment validation. ^v1

## Summary

Reaction time includes detection, alert dissemination and enforcement (§III-B). Coverage can impose a limit that faster reaction cannot overcome.

**Library interpretation.** Keep three quantities separate in an AI response exercise: how quickly a detector raises an alarm, how quickly every participating defender enforces it, and which replication routes remain outside that deployment. Reporting the first quantity alone would obscure both coordination delay and escape paths. A provider count would also be a poor substitute for measuring the paths an adversary can actually use.

It does not establish that infected instances have stopped computing, that persistent files have been removed, or that the vulnerable hosts cannot be reused. Each of those needs a separate measurement. A slow prepared-network AI campaign may offer time to coordinate, but its clock must be measured from first viable replication to completed protection, including any initially unseen interval. These historical simulation thresholds should guide the variables in that test; transferring their numeric values to adaptive AI would need new evidence.

## Key numbers

- §IV-B: <20 minutes / <2 hours; 1% over 24 hours.
- §V-D: 99.7% path coverage; 18% infection floor in the specified scenario.

## Methods and limits

Random IPv4 scanning; Code-Red susceptibility and historical AS topology. No infected-host cleanup. Polymorphism weakens shared signatures (§III-B).
