---
type: "source"
kind: "paper"
title: "Automating Network Application Dependency Discovery: Experiences, Limitations, and New Solutions"
author: ["Chen, Xu", "Zhang, Ming", "Mao, Z. Morley", "Bahl, Paramvir"]
issued: "2008-12"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/osdi-08/automating-network-application-dependency-discovery-experiences-limitations-and"
bib: "page"
doi: "10.5555/1855741.1855750"
license: "OSDI 2008 consent: complete noncommercial educational/research reproduction"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Automating Network Application Dependency Discovery: Experiences, Limitations, and New Solutions

**Provenance.** Original OSDI 2008 paper, found from the assigned question. Read the 14-page [Microsoft-hosted edition](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/orion.pdf), focusing on methods, evaluation and limitations, with direct image checks of Tables 2–3 on physical PDF p.11. USENIX's presentation record dates it December 8, 2008; Microsoft's January catalogue date is not used. The DOI-like ACM identifier 10.5555/1855741.1855750 returned HTTP 404 from the bibliographic helper and remains unverified. Orion - Automating network application dependency discovery - Full text preserves the read edition.

**Who is behind it.** University of Michigan and Microsoft Research authors evaluate their own system and reimplement earlier systems inside Microsoft's production network. They consulted application owners, and deliberately favor avoiding false negatives over minimizing the candidate list. This is not an independent replication of Sherlock.

## Facts

- The observation covered "2,048 clients" in nine LANs and two production servers over two weeks in January 2008 (§7). Application owners supplied the ground truth for five client applications and two server applications (§7.1). Original study; client aggregation also used host-cluster naming/configuration knowledge (§5.3.2). ^f1
- Table 2 reports client results below; there is "no false negative" for these client applications (§7.2). Percentages are this reader's calculations: precision = TP/(TP+FP), recall = TP/(TP+FN). Original January 2008 study; cells visually checked on PDF p.11. ^f2

| Client application | TP | FP | FN | Derived precision | Derived recall |
|---|---:|---:|---:|---:|---:|
| Exchange | 6 | 26 | 0 | 18.8% | 100% |
| DFS | 8 | 13 | 0 | 38.1% | 100% |
| Sharepoint | 6 | 3 | 0 | 66.7% | 100% |
| Office Communicator | 11 | 77 | 0 | 12.5% | 100% |
| Source Depot | 4 | 4 | 0 | 50.0% | 100% |

- Table 3's Exchange server has TP=7, FP=34, FN=1: derived precision 17.1%, recall 87.5%. Sharepoint server has 9/6/1: 60.0% precision, 90.0% recall. The paper explicitly reports "two true dependencies" missed on servers (§7.2). Original January 2008 evaluation; cells visually checked on PDF p.11. ^f3
- The authors blocked each client candidate service with a firewall and reset cache/state between tests: "roughly one working day" identified 35 true dependencies among 158 candidates (§7.2.1). Servers were not intervention-tested because the researchers lacked control of them. This validates candidates for exercised application functions; it cannot recover an absent candidate. Original experiment. ^f4
- Statistical convergence took "two to nine days" across applications (§7.3); 10,000–300,000 flows were needed for stable outputs. Exchange client convergence required about 200 hours; service extraction from accumulated statistics took under two minutes (§7.4.3). These are distinct observation and computation clocks. Original January 2008 measurements. ^f5
- Orion can miss dependencies "that rarely occur" (§5.4), with DHCP given as an example. The authors propose generating workloads; failover/load-balanced service aggregation needs cluster information beyond packet headers (§5.3.2). Original limitation, not a measured recall result for backups or failover. ^f6

## Views

- Chen and coauthors recommend combining statistical discovery with controlled tests. Their reasoning is that timing correlation cannot always distinguish true dependencies from coincidental use and that discarded true edges are difficult to recover (§§5.4, 7.2.1). Confidence is qualitative and based on five applications. ^v1

## Summary

Orion builds delay histograms for candidate service pairs, filters noise and detects characteristic spikes instead of using Sherlock's fixed co-occurrence interval. It substantially reduces candidate sets, but high recall coexists with substantial false-positive burdens. Across the five client applications, 35 true and 123 false candidates give derived micro-precision 22.2% before manual tests. The two server examples collectively recover 16/18 true edges with 40 false edges, or 28.6% micro-precision and 88.9% recall. These aggregates describe only the studied ground truth.

In the same January dataset, Sherlock reimplementations were tuned for roughly comparable false negatives. For example, its 10 ms setting finds Exchange client's 6 true edges alongside 178 false edges, while its 100 ms setting gives 6 alongside 57; both have zero false negatives (Table 2). These results should not be transferred to other workloads without qualification.

## Key numbers

- Tables 2–3: client precision 12.5–66.7%, recall 100%; server precision 17.1%/60.0%, recall 87.5%/90.0% (^f2–^f3).
- Two-week source trace, two-to-nine-day convergence, under-two-minute extraction, plus a working day of candidate validation (^f1, ^f4–^f5).

## Methods and limits

Ground truth is application-owner knowledge, with controlled client testing after candidate selection. It is not a source-code census of every dormant execution path. Clients are pooled (7–230 depending on application; §7.3), potentially producing a superset of any one client's dependencies. Dynamic peer-to-peer workloads, untrusted endpoint data and adversarially hidden dependencies were not tested. A stable output is not proof that an unexercised dependency does not exist. Complete reproduction is permitted by the [OSDI 2008 event consent form](https://www.usenix.org/legacy/events/osdi08/instrux/osdi08consent.html), Notice Request; full text includes that notice.
