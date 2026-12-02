---
type: source
kind: paper
title: "Microarchitectural Security of AWS Firecracker VMM for Serverless Cloud Platforms"
author: ["Weissman, Zane","Tiemann, Thore","Eisenbarth, Thomas","Sunar, Berk"]
issued: 2023-11-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2311.15999"
arxiv: "2311.15999"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes","Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Microarchitectural Security of AWS Firecracker VMM for Serverless Cloud Platforms

**Provenance.** arXiv metadata and PDF §§1.1,4–6, Tables 2–4; found by Firecracker isolation searches.

**Who is behind it.** Worcester Polytechnic Institute and Lübeck security researchers; independent attack testing.

## Facts

- Against tested Medusa variants, "only one is mitigated by nosmt alone" (§5.1.1, PDF p.9). Original July 2023 setup; host MDS mitigation closed additional variants (Table 2). ^f1
- Spectre-PHT remained effective when "both VMs" were pinned "to the same physical thread" (§5.3.1, PDF p.11). Original July 2023 time-sharing experiment. ^f2

## Views

- AWS told authors production services were unaffected because of additional measures (§1.1); correspondence, not independently tested production evidence. ^v1

## Summary

A microVM boundary does not automatically clear speculative execution state. Disabling simultaneous multithreading blocks several channels but leaves some time-shared-core routes. Host, guest and microcode mitigations must be assessed together. This complements [[Escaping SPACE - Part I]]: successful network confinement and unsuccessful VM escape trials answer different questions from microarchitectural leakage.

## Key numbers

- Firecracker 1.0.0 and 1.4.0; Intel Skylake 4114; host Linux 5.10, guest 5.4 (§5). Identical tested outcomes.

## Methods and limits

Proof-of-concept workloads on historical hardware/software; not evidence of current AWS production compromise.
