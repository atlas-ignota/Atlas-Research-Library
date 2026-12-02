---
type: source
kind: paper
title: "RoVista: Measuring and Analyzing the Route Origin Validation (ROV) in RPKI"
author: ["Li, Weitong","Lin, Zhexiao","Ashiq, Md. Ishtiaq","Aben, Emile","Fontugne, Romain","Phokeer, Amreesh","Chung, Taejoong"]
issued: 2023-10-24
publisher: "Proceedings of the 2023 ACM on Internet Measurement Conference"
link: "http://dx.doi.org/10.1145/3618257.3624806"
doi: "10.1145/3618257.3624806"
accessed: 2026-10-19
license: "https://creativecommons.org/licenses/by/4.0/ (DOI metadata); read MANRS-hosted author copy with its own ACM permission notice."
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["BGP routing security and RPKI deployment"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# RoVista: Measuring and Analyzing the Route Origin Validation (ROV) in RPKI

**Provenance.** Found through MANRS's research list; read the [MANRS-hosted paper](https://www.manrs.org/wp-content/uploads/2023/10/Research_RoVista_IMC_2023.pdf). DOI metadata verified the title/authors; publisher PDF returned 403.

**Who is behind it.** Virginia Tech, UC Berkeley, RIPE NCC, IIJ and Internet Society researchers.

## Facts
- The study covered "more than 28 K ASes"; "3,482 (12.3%)" were perfectly protected and "36.2%" showed no protection (§1). Original study, measured 2021-12-24–2023-09-12 (§4); percentages describe measured ASes, not every Internet network. ^f1
- High scores can be "due to their providers who implement ROV" (§7.2). As of the study window; original inference. Benefiting from filtering does not prove the AS deployed it. ^f2

## Views
- The authors recommend continuous auditing because selective policies and default routes can undermine protection (§§7–9). ^v1

## Summary
RoVista infers IPv4 reachability to naturally invalid prefixes using an IP-ID side channel, avoiding recruited probes. It finds partial protection much more common than perfect protection. Operator checks support some inferences, without turning the sample into a global deployment census.

## Key numbers
- Perfect measured protection: 3,482 ASes, 12.3% (f1).

## Methods and limits
The method depends on discoverable suitable hosts and available invalid prefixes. Protection scores combine local and upstream effects. The paper's 63.8% benefiting figure must not be labeled local ROV adoption.
