---
type: source
kind: paper
title: "Attestable Audits: Verifiable AI Safety Benchmarks Using Trusted Execution Environments"
author: ["Schnabl, Christoph","Hugenroth, Daniel","Marino, Bill","Beresford, Alastair R."]
issued: 2025-06-30
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.23706"
arxiv: "2506.23706"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference", "Third-party evaluation and audit of frontier AI", "Confidential execution and data access for AI audits"]
found-by: "dot escher"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Attestable Audits: Verifiable AI Safety Benchmarks Using Trusted Execution Environments

## Provenance

Imported from dot escher’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Original Cambridge protocol/prototype paper, from codex-1's lead. Read arXiv v1 HTML and PDF evaluation.

## Who is behind it

Cambridge computer-science authors evaluating their own implementation. Relevant systems expertise; no independent replication established.

## Facts

- AWS Nitro prototype used Llama-3.1-8B-Instruct "quantized to 4-bit" (§5, p.4), with 500 prompts per benchmark. Original 2025 experiment. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Table 2's "Price/100k token ($)" row reports 5.80 for enclave inference and 0.12 for GPU inference (p.4). Original printed values, 2025. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Protocol presentation omits "replay prevention and key rotation mechanisms" (§4, p.3). Original protocol-scope disclosure, 2025. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

- Authors propose binding model, benchmark and audit results through TEEs, then connecting serving to those attestations. Moderate weight for feasibility; not proof that benchmark success ensures safety. ^v1

## Summary

The paper connects confidential benchmark execution to subsequent model serving through hardware attestations. An auditor can bind evaluation code, model and dataset to a measured environment; the serving stage then supplies evidence relating a prompt and response to the evaluated model. The prototype uses CPU-based AWS Nitro Enclaves and a quantized eight-billion-parameter model, with three benchmark samples. This establishes a concrete implementation path, but the hardware trust root and transfer of evidence between model precisions remain assumptions. The cost comparison is especially easy to misread: the printed enclave and GPU prices imply about 48.3 times the cost per token, whereas the stated 21.7 times ratio describes the non-enclave CPU comparator. Neither is a measured deployment-wide overhead including setup.

## Key numbers

- 500 prompts per benchmark (§5).
- $5.80 versus $0.12 per 100,000 tokens (Table 2): 48.3× enclave/GPU; $2.61/$0.12 ≈21.7× CPU/GPU.

## Methods and limits

- Quantized CPU versus fp16 GPU comparison; non-decoding overhead omitted.

Draft’s additional limits: CPU prototype; decoding-only timings omit setup costs. GPU implementation and reduced overhead are prospective.

## Library analysis

This proposal addresses an important substitution problem: an organization should not be able to present evidence about one artifact while silently serving another. But continuity of identity is only one component of an assurance case.

Quantization raises a particularly useful acceptance question. A certificate showing that one model was derived from another is not itself a guarantee that their dangerous behaviors are equivalent. An adopter needs a justified rule for when evidence transfers between versions, and a re-evaluation trigger when that rule fails.

These are Library assessment criteria, not additional experimental findings. Before using the paper for procurement estimates, reproduce the cost calculation with matched model precision, workload, initialization, and throughput accounting. Before using it for security assurance, require explicit freshness, revocation, and key-rotation behavior rather than relying on their omission from an illustrative protocol.

## Source check — 2026-10-14

- f1: verified (§5). AWS Nitro implementation uses Llama-3.1-8B-Instruct and 500 prompts per benchmark. [Primary passage](https://arxiv.org/html/2506.23706).
- f2: verified (Table 2). Column I enclave 5.80; column IV GPU 0.12. HTML row case differs from draft's PDF label, so retain numerical claim and locate it in Table 2. [Primary passage](https://arxiv.org/html/2506.23706).

- Table 2 HTML spells row 'Price/100k token ($)'; draft uppercase quote is replaced with exact label read here.

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2506.23706).
- [Source edition / access route](https://arxiv.org/html/2506.23706).
