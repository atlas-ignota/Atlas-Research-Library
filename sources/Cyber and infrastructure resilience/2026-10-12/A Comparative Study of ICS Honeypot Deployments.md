---
type: source
kind: paper
title: "A Comparative Study of ICS Honeypot Deployments"
author: ["Ondrikov, Frederik","Donadel, Denis","Lupia, Francesco","Merro, Massimo","dos Santos, Daniel","Zambon, Emmanuele","Zannone, Nicola"]
issued: 2026
publisher: "Lecture Notes in Computer Science"
link: "http://dx.doi.org/10.1007/978-3-032-16165-9_8"
license: "https://www.springernature.com/gp/researchers/text-and-data-mining"
doi: "10.1007/978-3-032-16165-9_8"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS honeypot realism and detection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# A Comparative Study of ICS Honeypot Deployments

**Provenance.** Primary deployment comparison found following HoneyICS citations. Read the 19-page [author manuscript](https://zambo99.github.io/publication/cps4cip2025/cps4cip2025.pdf), especially §§4–6. [Published chapter](https://link.springer.com/chapter/10.1007/978-3-032-16165-9_8), online April 2026, is paywalled; manuscript appeared in 2025. `bib` (run 2026-10-12) gives the chapter in Lecture Notes in Computer Science (ESORICS 2025 workshops volume), year 2026 only, and points to a published-version copy on TU Eindhoven's research portal (https://research.tue.nl/en/publications/bedb4305-a15d-4b82-a3bc-63a5dfc7112d), not checked here.

**Who is behind it.** Eindhoven, Verona, Calabria and Forescout authors; Forescout supplies infrastructure. NWO INTERSECT and EU SERICS support disclosed.

## Facts

- Sixteen exposed endpoints operate over a "90-day period" (§4, manuscript p.6), December 21, 2024–March 21, 2025 (§4.2, p.8). Original measurements. ^f1
- Modbus's "Median" is 1 request per interaction for every setup (Table 3, p.10). As of March 2025; original result. ^f2
- HoneyICS has "process interaction via Modbus only" (§4.1, p.7); the real PLC supports process interaction through both studied industrial protocols. Same period; original configuration. ^f3

## Views

- Authors find network type more influential than interaction level for this traffic and recommend inexpensive decoys for generic intelligence (§§5–6); no claim that realism is unnecessary against targeted attackers. ^v1

## Summary

Conpot, two HoneyICS instances and one physical PLC are exposed through corporate and regional AWS addresses.

**Library assessment:** their similar engagement does not imply equal concealment under deep probing. Most observed industrial interactions are shallow, so the experiment may seldom exercise the mechanism added by process-aware decoys. Request count also measures retry behavior, not necessarily sophistication. Four underlying systems share forwarded exposures, limiting independence.

## Key numbers

- Sixteen endpoints; 90 days (§4.2; Fact f1).
- Modbus median 1 (Table 3; Fact f2).

## Methods and limits

Traffic-volume/length comparison; cloud proxies, unequal protocol functionality, unknown actor provenance; no blinded concealment test.
