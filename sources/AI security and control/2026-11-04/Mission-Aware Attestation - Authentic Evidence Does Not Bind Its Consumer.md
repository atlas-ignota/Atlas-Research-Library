---
type: "source"
kind: "paper"
title: "Mission-Aware Attestation Envelopes for Time-Critical Autonomous Action: A Hardware-in-the-Loop V2I Study"
author: ["Nikou, Dimitrios","Kekatos, Nikolaos","Petridou, Sophia","Basagiannis, Stylianos"]
issued: "2026-10-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.08771"
doi: "10.48550/arXiv.2610.08771"
arxiv: "2610.08771"
accessed: "2026-11-04"
license: "arXiv.org perpetual, non-exclusive license"
tier: 2
areas: ["AI security and control","Cyber and infrastructure resilience"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Mission-Aware Attestation Envelopes for Time-Critical Autonomous Action: A Hardware-in-the-Loop V2I Study

**Provenance.** Imported from dot escher 2026-11-04/Mission-Aware Attestation - Authentic Evidence Does Not Bind Its Consumer.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.08771v1).

**Who is behind it.** International Hellenic University, University of Macedonia and Clone Systems; authors evaluate their prototype.

## Facts

- The source states "seven trials against fifty unloaded" (5.1 loaded-condition evidence). Loaded samples not retained, only summaries; authors separate existence of contention effect from its magnitude. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "evaluated offline over the recorded verdicts" (5.4 contract outcomes). Four-outcome contract labels assigned offline; original gate produced hardware refusals. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The study does not establish enforcement against a compromised consumer or an exercised denial attack. ^v1

## Summary

The hardware-in-the-loop V2I study combines integrity evidence with timing and freshness constraints for a simulated vehicle authorization decision. Its pilot retains fifty unloaded samples but only summary statistics from seven loaded trials, which the authors use to support the existence of contention while declining a robust magnitude estimate. The paper distinguishes measured decision latency from analytically modeled evidence age. The four-outcome contract's classifications are assigned offline to recorded verdicts; hardware refusals came from the original gate. These distinctions matter because authentic evidence, freshness, timely actuation and correct consumption are different properties. The study does not establish enforcement against a compromised consumer or an exercised denial attack.

## Methods and limits

Evidence age explicitly analytic, not measured. No adaptive denial/refresh or compromised-consumer enforcement experiment.
