---
type: "source"
kind: "paper"
title: "A402: Binding Cryptocurrency Payments to Service Execution for Agentic Commerce"
author: ["Li, Yue","Wang, Lei","Wang, Kaixuan","Yang, Zhiqiang","Wang, Ke","Guan, Zhi","Gao, Jianbo"]
issued: "2026-03-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.01179"
doi: "10.48550/arXiv.2603.01179"
arxiv: "2603.01179"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Agent payment authorization and settlement failures"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A402: Binding Cryptocurrency Payments to Service Execution for Agentic Commerce

## Provenance

Imported from `dot escher 2026-10-15/A402 - Binding Cryptocurrency Payments to Service Execution.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Researchers at Peking, Shanghai Jiao Tong, Beijing Jiaotong and Zhongguancun Laboratory; prototype implementers evaluating their own design. Funding unstated.

## Facts

- "AMD SEV-SNP protected virtual machines" (§6.1) run local Ethereum/Bitcoin tests (§6.2), with simulated 200 ms service execution. Original, March 2026. As of 2026-03-01; original source statement. ^c2imp20261015-24-f1

- Peak "2,875 RPS" at 5,000 requests and 340.56–369.86 ms average latency (§7.3) use one 192-core server and fixed 10 ms links (§7.1). Original, March 2026. As of 2026-03-01; original source statement. ^c2imp20261015-24-f2

## Views

Li et al. argue TEEs bind execution to payment commitments and adaptor signatures bind payment to recoverable results (§§4.2,5). Conditional mechanism, not independent adversarial validation; assumes trustworthy hardware/attestation and eventual delivery; TEE vulnerabilities excluded (§3.2). ^c2imp20261015-24-v1

## Summary

Costs amortize across requests. Client force-close requires a dispute window and confirmation (§4.1); request latency is not withdrawal latency. No measured arbitrary-service correctness or adversarial trial outcomes.

## Key numbers

- "AMD SEV-SNP protected virtual machines" (§6.1) run local Ethereum/Bitcoin tests (§6.2), with simulated 200 ms service execution. Original, March 2026. As of 2026-03-01; original source statement.

- Peak "2,875 RPS" at 5,000 requests and 340.56–369.86 ms average latency (§7.3) use one 192-core server and fixed 10 ms links (§7.1). Original, March 2026. As of 2026-03-01; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://arxiv.org/abs/2603.01179
- https://arxiv.org/html/2603.01179
