---
type: source
kind: paper
title: "Practical challenges of control monitoring in frontier AI deployments"
author: ["Lindner, David", "Griffin, Charlie", "Korbak, Tomek", "Zimmermann, Roland S.", "Irving, Geoffrey", "Farquhar, Sebastian", "Cooney, Alan"]
issued: 2025-12-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2512.22154"
arxiv: "2512.22154"
doi: "10.48550/arXiv.2512.22154"
license: "CC BY 4.0"
tier: 1
bib: verified
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["AI control protocols and their limits"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
bib-checked: 2026-10-13
full-text-checked: 2026-10-13
---

# Practical challenges of control monitoring in frontier AI deployments

**Provenance.** Read [v1](https://arxiv.org/html/2512.22154v1) with a reader. Contains text aimed at AI readers; omitted. The supplied bibliography helper verified the record on 2026-10-13. The source contains text addressed to AI agents. Those passages are omitted from the retained full text.

**Who is behind it.** DeepMind, UK AISI and Oxford-affiliated researchers; conceptual safety analysis, not an operational audit.

## Facts

- Toy comparison uses "1,000" instances, ten actions/hour, 1% false positives and one-hour audits; fully-synchronous, semi-synchronous and asynchronous availability is ~1%, 91%, 100% (§2.2.1/Figure 2). Original model, December 2025. ^f1
- Ten coordinated attempts caught independently with probability 0.9 each give only ~35% all-attempt interception (Appendix E); original toy calculation, December 2025. Quote: "0.9". ^f2

## Views

- Authors state "Our case studies are hypothetical" (§6.2), requiring empirical validation of latency and detection rates; explicit uncertainty. ^v1

## Summary

Synchronous review blocks progress pending oversight; semi-synchronous review waits when flagged; asynchronous review lets work continue. Effective control requires trustworthy detection, oversight fast enough relative to harm, prevention or recovery, and a shutdown policy. Parallel agents and coordinated bursts break naive per-action assurance. Immediate exfiltration and reversible slow sabotage require different architectures. The analysis explains what a deployed monitoring claim must establish beyond nominal coverage.

## Key numbers

Toy availability: ~1%, 91%, 100% for synchronous, semi-synchronous, asynchronous (§2.2), under ^f1 assumptions.

## Methods and limits

Hypothetical cases; simplified probabilities; unresolved monitor trust and human red-team coverage.
