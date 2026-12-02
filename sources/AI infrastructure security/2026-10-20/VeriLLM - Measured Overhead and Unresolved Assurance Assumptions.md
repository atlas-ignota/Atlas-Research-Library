---
type: "source"
kind: "paper"
title: "VeriLLM: A Lightweight Framework for Publicly Verifiable Decentralized Inference"
author: ["Wang, Ke","Zhao, Zishuo","Song, Xinyuan","Li, Zelin","Xia, Libin","Tong, Chris","Shi, Bill","Qu, Wenjie","Yang, Eric","Ai, Lynn"]
issued: "2025-09-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2509.24257"
arxiv: "2509.24257"
version-date: "2026-01-22"
license: "CC BY 4.0"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Verifiable LLM inference protocols and checking assumptions"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# VeriLLM: A Lightweight Framework for Publicly Verifiable Decentralized Inference

**Provenance.** Imported from the October 20 Escher dot draft; checked v4 HTML, Table 4 cells and the official version history. Issued date is first submission; v4 is dated 2026-01-22. Earlier versions are the same work.

**Edition read.** [Pinned arXiv 2509.24257v4](https://arxiv.org/html/2509.24257v4).

**Who is behind it.** Gradient-affiliated and university researchers evaluate their own decentralized-inference prototype; no independent validation checked.

## Facts

- Experiments use a "hybrid 10-node cluster" on a 1 Gbps LAN and a local Hardhat testnet (Appendix D). As of v4, 2026-01-22; original implementation report. ^f1

- Authors report verification overhead of "0.78 % of total inference time" (§7.2.1). Table 4 separately gives verifier prefill 33 ms and commit/reveal 15 ms; row/header alignment checked. As of v4, 2026-01-22; original reported measurements. ^f2

- The introduction requires a "global honest majority", while Appendix B requires "at least one honest verifier per task". As of v4, 2026-01-22; original stated assumptions whose relationship is not clarified by this import. ^f3

## Views

- Wang and colleagues propose sampled recomputation and incentives as efficient inference assurance. The authors' efficiency claim remains conditional on accounting and trust assumptions. ^v1

## Summary

The prototype is relevant evidence, but component timings and differently phrased trust assumptions qualify the headline assurance claim.

## Key numbers

- Ten nodes; 33 ms verifier prefill and 15 ms commit/reveal (Appendix D; Table 4).

## Methods and limits

No implementation audit or replication. Analyst inference: component accounting needs clarification; slashing is not deployment shutdown.
