---
type: source
kind: paper
title: "Detection of Malicious and Low Throughput Data Exfiltration Over the DNS Protocol"
author: ["Nadler, Asaf","Aminov, Avi","Shabtai, Asaf"]
issued: 2017-09-25
publisher: "arXiv"
link: "http://arxiv.org/abs/1709.08395"
arxiv: "1709.08395"
license: "arXiv perpetual non-exclusive license"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Detection of Malicious and Low Throughput Data Exfiltration Over the DNS Protocol

**Provenance.** v1 HTML, evaluation and limitations; arXiv metadata read. v2 dated June 18, 2018 is another version; figures here are v1.

**Who is behind it.** Ben-Gurion and Akamai authors; original anomaly-detector evaluation.

## Facts

- High-throughput TPR was "99%" with FPR below 0.01%; low-throughput TPR "80%" with FPR below 1% (§I). Original 2017 evaluation, approximately 1 kb/h for the latter. ^f1

## Views

- Authors identify loss of generality "especially with regards to distributed attacks" (§VII); splitting domains and compromised popular-domain filtering are unresolved. ^v1

## Summary

Per-domain features and one-class classification distinguish high-volume tunnels more easily than sparse leakage. False-positive reduction removes apparently legitimate services, introducing assumptions about popularity and targeting. Detection accuracy is not a zero-capacity guarantee: a small undetected message can still coordinate independent agent samples.

## Key numbers

- 99% versus 80% TPR and their different FPR operating points (§I); see f1.
- High-throughput condition at least 10 KB/h (§I).

## Methods and limits

Real resolver logs with 1,782 generated attack cases (Table IV; §VI-B); anomaly model plus heuristic filtering. Despite broader introductory wording, malware cases were simulated. No adaptive-agent closure evaluation. Units retain the paper's mixed capitalization.
