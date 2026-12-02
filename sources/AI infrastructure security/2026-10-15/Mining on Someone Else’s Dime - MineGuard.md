---
type: "source"
kind: "paper"
title: "Mining on Someone Else’s Dime: Mitigating Covert Mining Operations in Clouds and Enterprises"
author: ["Tahir, Rashid","Huzaifa, Muhammad","Das, Anupam","Ahmad, Mohammad","Gunter, Carl","Zaffar, Fareed","Caesar, Matthew","Borisov, Nikita"]
issued: "2017"
publisher: "Lecture Notes in Computer Science"
doi: "10.1007/978-3-319-66332-6_13"
link: "http://dx.doi.org/10.1007/978-3-319-66332-6_13"
license: "http://www.springer.com/tdm"
bib: "verified"
retracted: false
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
---

# Mining on Someone Else’s Dime: Mitigating Covert Mining Operations in Clouds and Enterprises

## Provenance
Primary RAID 2017 paper, found through cryptojacking-detector searches. Read the [author-hosted manuscript](https://seclab.illinois.edu/wp-content/uploads/2017/10/tahir2017mining.pdf), especially §§4–7 and Tables 3–4; bibliography verified with the supplied DOI helper. Author copy and Springer chapter are versions of one work. No code rerun.

## Who is behind it
University of Illinois Urbana-Champaign, Carnegie Mellon and Lahore University of Management Sciences researchers evaluate their own prototype. Relevant systems and security affiliations are on the manuscript. Funding was not established in the passages read. The argument assumes miners seek profitable proof-of-work, a material limitation for transferring its conclusions to autonomous AI.

## Facts
- CPU deployment samples a process for "2 seconds" per test vector (§5); matching a new sample averaged 8 ms, with classification itself 32 microseconds (§6). GPU training instead used a "120 second execution window" because nvprof did not support live periodic sampling (§5). Original 2017 measurements; two seconds is neither a demonstrated GPU onset-to-alert time nor a fleet scheduling guarantee. ^f1
- Table 3's VM-level closed-world FPR/FNR are 0.27%/0.26%; unseen-miner values are 5.63%/4.52%. With VM interference, FPR rises to 2.12% for known miners and 6.77% for unseen miners. The unit is "per sample basis" (§6), over 100 runs with reported confidence intervals. Original 2017 experiment, not tenant-day false shutdown rates. ^f2
- Majority voting over an application's samples gave zero observed FPR but VM-level FNR 16.33% in the open-world test (Table 4, §6). The authors use "simple majority" (§6). Original 2017 result; its longer aggregation cannot inherit the single-sample clock unchanged. ^f3
- The benign comparison comprises "39 applications" (§5), drawn from CloudSuite, SPEC2006, Rodinia and Parboil. All experiments used one Core-i7 2600K/GTX960 machine with 8 GB RAM (§5). Original 2017 setup, not a production cloud exposure denominator. ^f4

## Views
- Tahir and colleagues argue that mining algorithms leave intrinsic hardware signatures, and that camouflage costs enough mining throughput to make evasion unattractive (§§3,6–7). Their masking-thread experiment supports this for one Litecoin modification; their broader claim is extrapolation, without a quantified confidence level. Low hash rates are explicitly a possible evasion (§7). ^v1

## Summary
MineGuard profiles hardware performance counters from outside a guest VM, then classifies repeated proof-of-work computation. Its design includes suspending a flagged VM and checking the tenant's other VMs. The paper measures classification and a limited masking attack, rather than the elapsed time to locate and stop an entire malicious deployment.

The result most relevant to early warning is the trade-off between the decision unit and alarm reliability. Individual short CPU samples produce quick decisions, but unseen miners and mixed workloads substantially increase false positives. Voting over more samples removes observed false positives in this experiment while increasing missed mining. The sampling interval, polling order across a fleet, aggregation and response each contribute a separate delay.

The signatures target known proof-of-work algorithms. The benign applications and older hardware do not establish discrimination between authorized inference and an unauthorized copy of the same model. An AI that values persistence could also accept the low throughput that the paper dismisses as uneconomic for a miner.

## Key numbers
- CPU sample 2 s; matching 8 ms; GPU training window 120 s (§§5–6; f1).
- VM sample FPR 0.27% known / 5.63% unseen; interference 2.12% / 6.77% (Table 3; f2).
- VM open-world application voting: observed FPR 0%, FNR 16.33% (Table 4; f3).

## Methods and limits
Single-machine benchmark; mining and benign application samples, not an unsolicited fleet incident stream. Limited adversarial masking test; no spreading agent, adaptive defender, measured tenant-wide suspension, or verified residual-copy inventory. Per-sample FPR cannot be converted directly into alarms/day without exposure and correlation information.
