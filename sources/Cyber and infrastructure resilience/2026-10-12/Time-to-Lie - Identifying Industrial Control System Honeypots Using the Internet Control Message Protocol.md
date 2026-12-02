---
type: source
kind: paper
title: "Time-to-Lie: Identifying Industrial Control System Honeypots Using the Internet Control Message Protocol"
author: ["Williams, Jacob","Edwards, Matthew","Gardiner, Joseph"]
issued: 2024-10-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2410.17731"
doi: "10.48550/arXiv.2410.17731"
arxiv: "2410.17731"
accessed: 2026-10-12
license: "CC BY 4.0"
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

# Time-to-Lie: Identifying Industrial Control System Honeypots Using the Internet Control Message Protocol

**Provenance.** Primary internet-measurement preprint found by ICS fingerprinting searches. Read v1 method, results and discussion. `bib` (run 2026-10-12) confirms the arXiv record and found no retraction.

**Who is behind it.** University of Bristol security researchers; original measurement rather than a vendor's product evaluation.

## Facts

- Shodan queries produce "8410 unique devices"; completed probes leave "5141 valid results" (§4). As of 2024-10-23; original measurements. ^f1
- TTL reconstruction is approximate because of the "asymmetric nature of internet routing" (§3.2). Same date; original methodological qualification. ^f2

## Views

- Authors recommend attention to basic network configurations alongside protocol and physics realism (§5): trivial leaks can defeat expensive emulation. No probabilistic guarantee stated. ^v1

## Summary

The study compares reconstructed packet TTLs with genuine Siemens reference devices, ordinary OS defaults and Shodan honeyscores.

**Library assessment:** a plausible process is only one concealment layer. Network-stack or hosting-context leaks can reveal a software decoy before an attacker studies registers. Conversely, TTL matching is a repairable configuration issue and is not proof that every high-interaction decoy is detectable. Agreement with Shodan is agreement between heuristics, not independently verified real/decoy labels. The sampled set deliberately includes known honeypot strings, and unreachable devices disappear from analysis. These choices limit prevalence and accuracy claims.

## Key numbers

- 8,410 sampled; 5,141 probe-complete (§4; Fact f1).

## Methods and limits

Reference PLCs, ping/traceroute reconstruction and heuristic comparison; Siemens scope, routing uncertainty, enrichment with known decoy strings, no operator ground truth.
