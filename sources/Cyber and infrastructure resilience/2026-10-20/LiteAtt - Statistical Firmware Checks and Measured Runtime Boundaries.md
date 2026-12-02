---
type: "source"
kind: "paper"
title: "LiteAtt: Secure and Seamless IoT Services Using TinyML-based Self-Attestation as a Primitive"
author: ["Kohli, Varun","Sikdar, Biplab"]
issued: "2026-03-20"
publisher: "arXiv"
link: "https://arxiv.org/abs/2603.19727v1"
arxiv: "2603.19727"
accessed: "2026-10-20"
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY-NC-ND 4.0"
---

# LiteAtt: Secure and Seamless IoT Services Using TinyML-based Self-Attestation as a Primitive

**Provenance.** Checked [v1](https://arxiv.org/html/2603.19727v1). Both helper lookups return v2's different title; this note retains v1's title and bib: page. [V2](https://arxiv.org/abs/2603.19727v2), dated 2026-05-25, was not substantively read.

**Who is behind it.** A*STAR/NUS researchers evaluate their own Arduino prototype.

## Facts

- Mean accuracy is "98.7%" across 23 firmware cases (Table IV; §VII-A). The unsafe class includes other legitimate firmware, not just malware (§VI-B). As of 2026-03-20 v1; original experiment. ^f1
- Portenta C33 total latency is 0.27–1.29 ms; Nano 33 BLE reaches 4.05 ms (Table V, Total/Latency). Energy uses a "datasheet-derived energy model" (§VII-C2). As of v1; original measurements/model; HTML cells checked. ^f2
- Assurance is "statistical security (not cryptographic)" (§VIII-C1). Stack/heap coverage and side-channel/physical attacks remain outside this evaluation (§X). As of v1; original scope. ^f3

## Views

- Kohli and Sikdar argue for practical local firmware checking, contingent on classifier and trusted-execution assumptions. ^v1

## Summary

Reported feasibility concerns curated firmware footprints. It establishes neither exact integrity proof nor unrestricted-adversary robustness.

## Key numbers

- f1–f2 retain accuracy and device-specific latency.

## Methods and limits

No code, proof or replication verified; summary shortened for reproduction limits.
