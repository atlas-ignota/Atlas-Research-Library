---
type: "source"
kind: "paper"
title: "CloudRadar: A Real-Time Side-Channel Attack Detection System in Clouds"
author: ["Zhang, Tianwei","Zhang, Yinqian","Lee, Ruby B."]
issued: 2016
publisher: "Lecture Notes in Computer Science"
link: "http://dx.doi.org/10.1007/978-3-319-45719-2_6"
doi: "10.1007/978-3-319-45719-2_6"
accessed: "2026-10-15"
license: "http://www.springer.com/tdm"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Cyber intrusion discovery and response-time measurements"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
container-title: "Research in Attacks, Intrusions, and Defenses: RAID 2016"
collection-title: "Lecture Notes in Computer Science"
volume: 9854
page: "118–140"
edition: "Author-hosted 22-page manuscript; publication metadata identifies the 23-page RAID 2016 chapter"
reviewed-url: "https://yinqian.org/papers/raid16.pdf"
---

# CloudRadar: A Real-Time Side-Channel Attack Detection System in Clouds

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete author manuscript read; published-edition metadata matched, final text uninspected.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://yinqian.org/papers/raid16.pdf>).

## Who is behind it
NSF-funded academic system designers, invested in prototype feasibility.

## Facts
- From victim "sensitive operations" start to alarm, five-point windows with 1-ms sampling yielded 5.11004/5.10757 ms for Prime-Probe/Flush-Reload (§7.2, Table 2, p.17). As of 2026-10-15 reading; original source account. ^c2i1209-16-f1
- Five-point windows produced false positives "close to 0"; one-point reached 20–30%. Finer sampling reduced latency but worsened accuracy (§7.1, pp.15–17; §7.2). As of 2026-10-15 reading; original source account. ^c2i1209-16-f2
- Monitoring consumes three dedicated cores; counter multiplexing "may miss attacks" as vCPUs scale (§8.3, p.19). As of 2026-10-15 reading; original source account. ^c2i1209-16-f3

## Methods and limits
Four-server OpenStack prototype; known application signatures. The 100 repetitions concern cryptographic-operation identification, not a specified timing denominator. Latency repetitions/dispersion and alarm-to-isolation time are unreported; adaptive-evasion testing is deferred.

## Views
Authors judge latency timely because extraction generally needs multiple operations. ^c2i1209-16-v1

## Summary

CloudRadar correlates a victim VM’s cryptographic-operation activity with another VM’s cache behavior using hardware performance counters. It demonstrates millisecond-scale alarms for two cache side-channel attacks. Window length and sampling interval trade latency against accuracy: the fastest settings should not be combined with the accuracy of slower settings. Three dedicated cores and limited counter capacity constrain scaling, so these are experiment-specific detector measurements rather than universal response bounds.

## Key numbers

- w=5, 1-ms sampling: Prime-Probe 5110.04 µs, Flush-Reload 5107.57 µs (§7.2 Table 2).
- w=1 false positives up to 20–30%; w=5 close to zero under tested conditions (§7.1).
- Three exclusive physical cores (§8.3).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §7.2 p. 17, detection-latency definition and Table 2 and §7.1 p. 16. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

