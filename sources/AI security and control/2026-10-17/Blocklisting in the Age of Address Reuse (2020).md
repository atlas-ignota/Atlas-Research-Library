---
type: "source"
kind: "paper"
title: "Quantifying the Impact of Blocklisting in the Age of Address Reuse"
author: ["Ramanathan, Sivaramakrishnan", "Hossain, Anushah", "Mirkovic, Jelena", "Yu, Minlan", "Afroz, Sadia"]
issued: 2020-10-27
publisher: "Proceedings of the ACM Internet Measurement Conference"
link: "http://dx.doi.org/10.1145/3419394.3423657"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Blocking errors, appeals and service restoration"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
doi: "10.1145/3419394.3423657"
status: "unreviewed"
standing: "noncanonical"
---

# Quantifying the Impact of Blocklisting in the Age of Address Reuse

**Provenance.** Read the author-institution [PDF](https://www.isi.edu/people-mirkovic/wp-content/uploads/sites/52/2023/10/imc2020.pdf), found from blocklist collateral-damage citations. DOI metadata verified. Printed pp. 360–369.

**Who is behind it.** Researchers at USC/ISI, Harvard and ICSI/Avast. Work supported by US/UK government research funding and NSF (p. 366). Uses technical inference to identify shared/reassigned addresses, not an adjudicated ledger of innocent users' blocking complaints.

## Facts

- "151 IPv4 public blocklists" were monitored August 3–September 10, 2019 and March 29–May 11, 2020, for 83 days total; 2.2 million distinct IPs (p. 363, §4). Original crawler data. ^f1
- "reused addresses are present in many blocklists": sixty percent contained NATed addresses and 53% dynamic addresses (§5, pp. 364–365). These are shares of lists with at least one reused address, not shares of wrong entries or mistaken actions. ^f2
- Listing means: NATed addresses removed within ten days, dynamic within three, all addresses within nine. "Within two days, 77.5% of all dynamic addresses" were removed, compared with 60% NATed and 42% all addresses (§5, p. 365). Original listing-duration observations, not confirmed-mistake correction clocks. ^f3
- Some reused addresses persisted for "the entire monitoring period of 44 days"; one shared address had "78 active users" (p. 365). Forty-four days is right-censored observation, not a measured maximum recovery time. Users are inferred from BitTorrent activity; no record shows every one actually denied service. ^f4

## Views

- Authors argue IP reputation is too coarse under address reuse and recommend differentiating reused addresses or applying more selective treatment according to use case (§6–7). Their measured result establishes exposure to collateral blocking, not innocence of every reused IP. ^v1

## Summary

The paper supplies a structural reason that a correctly identified abusive IP can still be a wrong target for broad blocking. NAT shares identifiers across concurrent users; dynamic addressing passes an identifier from one user to another. The authors combine a BitTorrent crawler and RIPE Atlas logs with public blocklists to identify potential exposure.

Listing persistence can last days or the entire available observation window. However, list membership is not necessarily an observed denial, and reuse alone does not establish what fraction of entries are unjustified. The study does not submit correction requests or time reinstatement of a confirmed innocent user's service. Its contribution is a measured shared-identifier mechanism and bounded persistence, rather than a population false-positive rate.

## Key numbers

151 lists; 83 monitoring days across two periods; mean listing 10/3/9 days for NATed/dynamic/all; 44-day censored tail (^f1–^f4).

## Methods and limits

RIPE Atlas coverage emphasizes Europe/North America; /24 dynamic-address boundaries can over- or underestimate reuse. BitTorrent detects a lower bound of concurrent users. No sampled operator verdicts or complete wrongful-block recovery tails. PDF p. 360: "to post on servers or to redistribute to lists, requires prior specific permission and/or a fee." No full text reproduced.
