---
type: "source"
kind: "paper"
title: "Capturing and Enhancing In Situ System Observability for Failure Detection"
author: ["Huang, Peng","Guo, Chuanxiong","Lorch, Jacob R.","Zhou, Lidong","Dang, Yingnong"]
issued: 2018-10
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/osdi18/presentation/huang"
original: "https://www.usenix.org/system/files/osdi18-huang.pdf"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Capturing and Enhancing In Situ System Observability for Failure Detection

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.usenix.org/system/files/osdi18-huang.pdf.

## Who is behind it
Distributed-systems researchers at Johns Hopkins, ByteDance and Microsoft; Azure Research Award support. Developers evaluate their own detector, Panorama.

## Facts

- Panorama detected 15 reproduced historical gray failures under 7 seconds; comparison approaches detected one under 300 seconds. Exact wording: "less than 7 s" (Abstract, p.1). As of 2018 experiments; Original source’s study, design or operational account; not independently replicated. ^f1
- 25-hour ZooKeeper workload; 705 non-HEALTHY verdicts. All negative observations occurred during the first 22 seconds of bootstrapping. Verdicts are not independent trials. Exact wording: "797,219 verdicts" (§ 7.6, p.12). As of 2018 experiments; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Huang et al. advocate observing requesters' actual interactions, not just heartbeats (§ 1). Strong mechanism-level support, bounded by their experiments. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Panorama observes the interactions through which components actually use a distributed service, aiming to expose failures invisible to a simple health signal. The study reproduces historical gray failures and evaluates its own detector under controlled workloads. Detection results must be read separately from service restoration: identifying a dependency problem does not show that the system successfully recovered. The bootstrapping verdicts and overloaded-observer example also matter because observations themselves can be impaired. Multiple agreeing observers need not supply independent evidence when they share a fault. The design assumes a single administrative domain and mutually trusting components. This is useful mechanism evidence for testing functional health, with limited transfer to malicious reporting, arbitrary environments or a guaranteed recovery deadline.

## Key numbers

- Fifteen reproduced failures detected in under seven seconds (abstract, p.1). A 25-hour workload produced 797,219 verdicts, with 705 non-HEALTHY verdicts in the initial 22 seconds (§ 7.6, p.12); verdicts are not independent trials.

## Methods and limits
Single administrative domain; mutually trusting components (§ 2). Recovery integration and causal tracking remain future work (§ 8). Case-specific software versions and threshold sensitivity were not verified in this reading.
