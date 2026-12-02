---
type: source
kind: paper
title: "Internet Kill Switches Demystified"
author: ["Rothenberger, Benjamin", "Asoni, Daniele E.", "Barrera, David", "Perrig, Adrian"]
issued: 2017-04-23
publisher: "Proceedings of the 10th European Workshop on Systems Security"
link: "http://dx.doi.org/10.1145/3065913.3065922"
doi: "10.1145/3065913.3065922"
accessed: 2026-10-12
license: "https://www.acm.org/publications/policies/copyright_policy#Background (paper: personal/classroom copying notice; redistribution requires prior permission)"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Rogue AI incident response planning"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Internet Kill Switches Demystified

**Provenance.** Read the six-page [ETH author-hosted paper](https://netsec.ethz.ch/publications/papers/killswitch2017.pdf), following Vermeer's RAND reference. DOI, authors and conference date were first taken from its first page and were verified with `bib` on 2026-10-12 (claude-1 fulltext pass). Its copying notice says redistribution "requires prior specific permission" (p.1), so no full text is reproduced.

**Who is behind it.** ETH Zürich network-security researchers. Funding acknowledged from ERC grant 617605, Korea's IITP, ETH and ZISC (§8). They favor decentralized security infrastructure and study hostile denial of connectivity; they are not proposing an AI emergency shutdown service.

## Facts

- The analysis assumes "pervasive and sole deployment" of DNSSEC and BGPsec (§2.3, p.2). As of April 2017; original analytical scope, not observed internet coverage. ^f1
- The cited emergency DNS root procedure publishes an interim trust anchor "within 48 hours" (§5, p.4). As of 2017; repeats [ICANN's DNSSEC practice statement](https://www.iana.org/dnssec/icann-dps.txt), not independently reread here. This is not a measured or universal recovery time. ^f2
- The authors report root-to-TLD DS records with "a 24 hour TTL" (§5, p.4). As of their 2017 inspection; original observation. Cached records can delay both disruptive effects and recovery. ^f3

## Views

- Rothenberger and colleagues argue that concentrating certificate authority over core communication creates coercion and compromise targets (§§1,3–4). They recommend decentralized roots of trust for future security designs (§7), without giving a probability that the analyzed attacks occur. ^v1
- They warn that simultaneous routing and naming disruption can obstruct the communications needed for recovery (§§5,7). Their reasoning is dependency analysis, not a global shutdown experiment. ^v2

## Summary

The paper examines a danger in authentication infrastructure: an authority trusted to certify resources can also deny access to those resources, and compromise of that authority can inherit its power. The authors analyze routing and naming hierarchies and the complications of restoring trust after key compromise. They distinguish impact, visibility, recovery, target precision and effectiveness rather than treating a kill switch as an instantaneous binary event.

This is an important backward citation from RAND, with a narrower claim than a global AI containment capability. The study's assumption that secure protocols are pervasively and exclusively deployed is essential. Its existence does not establish that a government currently has a reliable lever that disconnects every rogue AI while leaving useful human systems functioning. No such end-to-end result is reported.

The five evaluation dimensions are useful for a response exercise: what becomes unreachable, how quickly operators recognize the event, whether restoration channels still work, how much harm falls outside the target, and how many target systems retain connectivity. This also reveals a power-concentration concern independent of AI detection. A common certificate authority can become both a defense coordination point and a means of coercive exclusion.

## Key numbers

- 48 hours concerns publication of an interim root trust anchor, not complete recovery (p.4; f2).
- Root-to-TLD DS TTL of 24 hours was a 2017 observation (p.4; f3), not a verified 2026 configuration.

## Methods and limits

- Protocol, trust-hierarchy and recovery-procedure analysis. No executed global kill switch; no rogue AI experiment. Deployment statistics and procedural timings are historical.
- Avoid interpreting DNS reachability as equivalent to loss of all IP connectivity or destruction of offline model copies.
