---
type: "source"
kind: "paper"
title: "Sketching the Readout of Large Language Models for Scalable Data Attribution and Valuation"
author: ["Ran, Yide","Xie, Jianwen","Wang, Minghui","Zheng, Wenjin","Zhang, Denghui","Li, Chuan","Xu, Zhaozhuo"]
issued: "2026-04-17"
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.16197"
doi: "10.48550/arXiv.2604.16197"
arxiv: "2604.16197"
accessed: "2026-10-15"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Backdoor scanning and poisoning forensics"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Sketching the Readout of Large Language Models for Scalable Data Attribution and Valuation

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Stevens Institute of Technology; Lambda; Columbia Mailman School of Public Health; UTHealth Houston

## Facts

- OLMo-3-32B, one tested sketch configuration: 6.2 MB index, 72.8 GB peak GPU memory; 100 test target generations against 5,000 candidates . Source text: "100 test target generations" (§3.2, Scalability and Efficiency). source edition 2026-04-17; original documented statement; checked 2026-10-15. ^c2i-20261015-138-f1
- Million-scale test: 1,005,000 candidates, 464 phrase-matched positives; Precision@10 5.9% versus BM25 3.0%; 963 MB index . Source text: "963 MB" (Appendix F.10, Table 35). source edition 2026-04-17; original documented statement; checked 2026-10-15. ^c2i-20261015-138-f2

## Views

Ran et al. favor forward-only attribution/valuation. Moderate weight for scoped retrieval; weak evidence for universal poisoning detection. ^c2i-20261015-138-v1

## Summary

RH lexical and GH semantic channels sketch output-head signals, not full-model influence (§2). See f1–f2 for denominators.

## Key numbers

- OLMo-3-32B, one tested sketch configuration: 6.2 MB index, 72.8 GB peak GPU memory; 100 test target generations against 5,000 candidates . (§3.2, Scalability and Efficiency).
- Million-scale test: 1,005,000 candidates, 464 phrase-matched positives; Precision@10 5.9% versus BM25 3.0%; 963 MB index . (Appendix F.10, Table 35).

## Methods and limits

Head concentration assumes stable norms and contracting backpropagation (§C.1). Truncation and omitted-body bias remain (§D.4). Large-pool labels include natural phrase occurrences; queries already exhibit the target behavior (§3.2). Retrieval is not causal provenance or proof of malicious origin.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

Edition note: ArXiv v2 header gives July 19; manuscript internal dateline April 20, 2026..

## Versions and access

- https://arxiv.org/abs/2604.16197v2
- https://arxiv.org/html/2604.16197v2
