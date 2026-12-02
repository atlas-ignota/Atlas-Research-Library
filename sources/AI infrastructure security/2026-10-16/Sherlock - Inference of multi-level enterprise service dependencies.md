---
type: "source"
kind: "paper"
title: "Towards highly reliable enterprise network services via inference of multi-level dependencies"
author: ["Bahl, Paramvir", "Chandra, Ranveer", "Greenberg, Albert", "Kandula, Srikanth", "Maltz, David A.", "Zhang, Ming"]
issued: "2007-08-27"
publisher: "ACM SIGCOMM Computer Communication Review"
link: "https://doi.org/10.1145/1282427.1282383"
doi: "10.1145/1282427.1282383"
bib: "verified"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Towards highly reliable enterprise network services via inference of multi-level dependencies

**Provenance.** Original SIGCOMM 2007 paper introducing Sherlock, found from the assigned question and followed into Orion and NSDMiner. Read the [Microsoft-hosted paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/sherlock_sigcomm_07.pdf), especially §§4–6 and 7; bibliography verified by the named helper.

**Who is behind it.** Microsoft Research networking researchers evaluate their own system in Microsoft's enterprise network, a testbed and simulation. Their main objective is fault localization; that evaluation must not be read as a dependency-discovery completeness study.

## Facts

- Administrators corroborated graphs for "fifteen production web and ﬁle servers" (§6.1). The overall deployment monitored 40 servers, 34 routers, 54 IP links and two LANs for three weeks, with agents on 23 of roughly 1,500 clients (§6). As of the 2007 experiment; original evaluation, without a reported TP/FP/FN dependency census. ^f1
- Web-portal dependency probabilities converged "At about 4,000 samples" (§6.1, Fig.11), ordinarily collected in a few working-day hours; true relationships began separating from the largest false relationship around 200 samples. This is one application's probability convergence, not an all-application recall curve. As of 2007; original measurement. ^f2
- Aggregation over "even 20 clients" reduced the illustrated false dependency to a trivial probability (§6.1, Fig.12). The algorithm uses a 10 ms co-occurrence interval, chance-coincidence filtering and aggregation (§4.1); this is not a 10 ms discovery time. As of 2007; original measurement. ^f3

## Views

- Bahl and coauthors consider automatically learned graphs useful for locating failures but expect some complicated applications to defeat discovery (§7). Confidence is qualitative. Operators supply redundancy/load-balancing information or scripts using names and DNS configuration (§4.2), so alternate paths are not established solely from observed traffic. ^v1

## Summary

Sherlock observes packet timing at hosts or network links, estimates conditional probabilities that one service is accessed shortly before another, and combines these relations with traceroute-derived network topology. Its inference graph then supports the separate Ferret fault-localization algorithm. A service is essentially an IP/port pair, rather than an independently identified application component.

The discovery evaluation demonstrates plausible graphs and convergence for common production services. Administrators checked fifteen server graphs; the paper does not enumerate a complete independent set of true and false dependency edges or publish aggregate discovery precision and recall. Its headline improvement in fault localization concerns a different endpoint. Later numerical comparisons belong to [[Orion - Automating network application dependency discovery]] and [[NSDMiner - Automated discovery of network service dependencies]], whose reimplementations and datasets differ.

## Key numbers

- Three-week deployment; 23 instrumented clients; 15 server graphs checked (§6, §6.1; ^f1).
- About 4,000 samples and a few hours for the illustrated portal probabilities to stabilize; no measured dormant-dependency coverage (^f2).

## Methods and limits

Ground truth: administrator corroboration, without an exhaustive edge denominator. Observation concerns active traffic; seldom-used services need pooled samples. Failover structure can come from operator knowledge. Configuration integrity, malicious telemetry manipulation, scheduled jobs and never-used backup paths were not evaluated. The first-page notice limits redistribution: "to post on servers" "requires prior speciﬁc permission"; no library full text made.
