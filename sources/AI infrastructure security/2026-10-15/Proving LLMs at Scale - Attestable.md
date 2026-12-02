---
type: source
kind: post
title: "Proving LLMs at Scale"
author: ["Attestable"]
publisher: "Attestable"
link: "https://attestable.com/blog/proving-llms-scale"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Proving LLMs at Scale

**Provenance.** Read complete extracted public text. Benchmark charts are images and were not read; numbers below appear in prose. No visible date, so issued omitted. No code, paper or external audit was linked from the announcement.

**Who is behind it.** Attestable, commercially promoting its own prover. Alpha results are developer-reported; claims about cryptographic security and formal verification were not independently validated.

## Facts

- The author labels measurements "alpha results" (opening performance discussion). Gemma 4 31B is reported at 53 tokens/s for batch one/context 16K and 77 tokens/s for batch four/context 4K on one H100 (Gemma case study). Accessed October 15, 2026; original self-report. ^f1
- Across successful configurations, proofs are "4.35 to 7.92 MiB" and CPU verification takes "157 to 648 milliseconds" (opening performance discussion). Same access date; original self-report, not verifier cost on every CPU. ^f2
- Current limits include "up to 16K tokens" and integer matrix multiplication (Our security and limitations). Same access date; original scope statement; nonlinear operations are described as floating point. ^f3

## Views

- Attestable argues proof generation has reached a more useful performance range and expects to remove its arithmetic/context limitations. No schedule or independent corroboration is provided. ^v1

## Summary

The announcement describes proofs binding committed weights, inputs, outputs and execution parameters. It reports a much larger-model alpha benchmark than the small CPU proof systems, with compact artifacts and fast checking.

These figures deserve follow-up, but their denominator requires care. Proving throughput is not ordinary autoregressive serving speed or demonstrated whole-request latency. The extracted text does not establish witness-generation inclusion, all benchmark configurations or a reproducible test procedure. Compare with [[Towards Proving Frontier-Scale LLM Inference]] only after aligning prompt/output positions, witness work, arithmetic and proof scope.

## Key numbers

- Gemma 4 31B: 53 tokens/s, batch one/16K; 77 tokens/s, batch four/4K; one H100 (f1).
- 4.35–7.92 MiB and 157–648 ms CPU checking across successful configurations (f2).

## Methods and limits

Vendor announcement, not an independently reproduced benchmark. Image-only quality/results charts not inspected. Quantized linear arithmetic differs from ordinary serving. No complete-workload, residual-capacity or research-use certification follows from these inference proofs.
