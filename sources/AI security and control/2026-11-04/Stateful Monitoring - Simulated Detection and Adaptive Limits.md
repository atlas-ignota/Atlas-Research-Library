---
type: "source"
kind: "paper"
title: "Stateful Online Monitoring Catches Distributed Agent Attacks"
author: ["Brown, Davis","Bhargav, Samarth","Santhanam, Arav","Hong, Kasper","Zhang, Ivan","Shtepel, Matan","Chern, Steffi","Robey, Alexander","Wong, Eric","Hassani, Hamed"]
issued: "2026-05-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.31593"
arxiv: "2605.31593"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Agent monitor attack construction and detection timing"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Stateful Online Monitoring Catches Distributed Agent Attacks

**Provenance.** Imported from dot escher 2026-11-04/Stateful Monitoring - Simulated Detection and Adaptive Limits.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2605.31593v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "number of attacker turns before a harmful turn is flagged" (§4, Time-to-detect definition). Not wallclock detection delay; missed campaigns assigned full trajectory length. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "Six redteamers attacked successive versions of our monitor over two months" (§5 Scale/Affordances). Whitebox cluster assignments/scores and reset/new-session abilities; adaptive hardening not independent production validation. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Earlier replay alarms do not by themselves show prevention of real-world harm. ^v1

## Summary

The monitor clusters weak suspicious signals across agent transcripts and occasionally escalates them to a language model. Its reported detection improvements use simulated datacenter traffic, where timing is measured in attacker turns rather than elapsed time. The authors also describe two months of whitebox red-teaming against successive monitor versions, with access to cluster assignments and suspiciousness scores. This probes adaptive behavior while also making the hardening sequence part of the experiment. The paper says stateful monitoring helps but does not solve distributed misuse; benefits depend on repeated clusterable evidence and background traffic. Earlier replay alarms do not by themselves show prevention of real-world harm.

## Methods and limits

Read abstract, metric definition, traffic-composition limit and redteam setup; no artifacts, replication or table/figure validation.
