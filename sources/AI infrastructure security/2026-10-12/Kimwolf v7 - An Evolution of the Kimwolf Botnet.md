---
type: source
kind: post
title: "Kimwolf v7: An Evolution of the Kimwolf Botnet"
author: ["Palo Alto Networks Unit 42"]
publisher: "Palo Alto Networks Unit 42"
link: "https://unit42.paloaltonetworks.com/kimwolf-v7-botnet-malware/"
accessed: 2026-10-12
tier: 3
areas: ["AI infrastructure security"]
topics: ["Durability and rebound after botnet takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Kimwolf v7: An Evolution of the Kimwolf Botnet

**Provenance.** Primary underlying report for [[Kimwolf botnet rebuilt to survive takedowns, researchers say]]. Read executive summary, C2 and infrastructure sections. Parsed primary header omits byline/initial date; it records an August 13, 2026 update, so `issued` is omitted.

**Who is behind it.** Commercial security vendor; technical findings accompany product promotion. Six ELF samples underpin clustering, not a population-wide shutdown test.

## Facts

- Discovery was "on Feb. 3, 2026" after December 2025 disruptions (Executive summary). Original observation; predates March 19's coordinated operation. ^f1
- It uses "five hard-coded public Ethereum RPC endpoints" to obtain ENS records resolving external C2 addresses (ENS resolution). Original reverse engineering, as of February 2026. ^f2
- ENS failure triggers a "hard-coded v3 Tor" service (Tor backup). Infrastructure analysis links 22 IP addresses in one Russian hosting network, December 18, 2025–February 3, 2026 (C2 clustering). Original observations. ^f3

## Views

- Unit 42 assesses greater C2 resilience. Library interpretation: August publication does not establish post-March recovery, and ENS records, RPC providers, physical hosts and infected devices remain distinct dependencies. ^v1
