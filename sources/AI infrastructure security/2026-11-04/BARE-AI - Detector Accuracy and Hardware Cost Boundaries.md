---
type: "source"
kind: "paper"
title: "BARE-AI: Bit-Flip Attack Resilience in AI Hardware through Built-in Performance Monitors"
author: ["Rahaman, Habibur","Bhattacharya, Swastik","Das, Sanjay","Basu, Kanad","Bhunia, Swarup"]
issued: "2026-10-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.08739"
arxiv: "2610.08739"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# BARE-AI: Bit-Flip Attack Resilience in AI Hardware through Built-in Performance Monitors

**Provenance.** Imported from dot escher 2026-11-04/BARE-AI - Detector Accuracy and Hardware Cost Boundaries.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2610.08739v2).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "cannot directly read or write on-die monitor state" (III-A3 Threat Model). Trusted firmware excludes attacker execution; compromised firmware and invasive attacks outside guarantee. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "not its exact original value" (III-B5 statistical filtering). Mean substitution recovers statistical regularity without golden weights. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Hardware validation and stronger repair remain unresolved. ^v1

## Summary

BARE-AI proposes activation-statistic monitoring for bit-flip attacks while placing monitor state in trusted on-die storage. The adversary cannot run code in the monitor's firmware layer or directly change that state; compromised firmware, fabrication Trojans and invasive probing fall outside the guarantee. The paper also separates its evidence streams: detection accuracy comes from a GPU-emulated classifier ensemble, while hardware overhead comes from synthesis of a different compact neural engine and scaled accelerator baselines. Statistical repair replaces extreme outliers with means rather than restoring original weights. These distinctions prevent translating detector accuracy into validated silicon behavior or complete model restoration. Hardware validation and stronger repair remain unresolved.

## Methods and limits

§IV-A explicitly separates GPU software ensemble evaluation from 28nm synthesis hardware overhead. No silicon/FPGA validation.
