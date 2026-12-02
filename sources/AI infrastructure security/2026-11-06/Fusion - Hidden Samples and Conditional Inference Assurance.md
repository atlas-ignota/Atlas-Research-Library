---
type: source
kind: paper
title: "Fusion: Efficient and Secure Inference Resilient to Malicious Servers"
author:
  - Dong, Caiqin
  - Weng, Jian
  - Liu, Jia-Nan
  - Zhang, Yue
  - Tong, Yao
  - Yang, Anjia
  - Cheng, Yudan
  - Hu, Shun
issued: 2023
publisher: Proceedings 2023 Network and Distributed System Security Symposium
link: http://dx.doi.org/10.14722/ndss.2023.23199
doi: 10.14722/ndss.2023.23199
accessed: 2026-11-06
license: No reuse licence/restrictive notice located in inspected official NDSS2023 PDF; parent can leave licence omitted/unverified.
tier: 2
areas:
  - AI infrastructure security
topics: ["Verifiable LLM inference protocols and checking assumptions"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Fusion: Efficient and Secure Inference Resilient to Malicious Servers

## Provenance

Original NDSS 2023 paper, found in the dot draft. Protocol/theorem assumptions and original benchmark table checked; Table VI row/column alignment was visually verified. No artifact replication. Other later-title variants were not inspected or conflated with this work.

Read edition: [https://www.ndss-symposium.org/wp-content/uploads/2023/02/ndss2023_s199_paper.pdf](https://www.ndss-symposium.org/wp-content/uploads/2023/02/ndss2023_s199_paper.pdf).

## Who is behind it

Seven authors at Jinan University; YaoTong at GuangzhouFongwell Data LimitedCompany. Chinese national/provincial research grants acknowledged on p.14. Authors evaluate their own cryptographic construction; no independent replication inspected.

## Facts

- Fusion mixes labeled public samples with shuffled duplicates of private queries. Acceptance tests public accuracy and "checking the consistency" of duplicate results; sampled quality is not an assertion of externally approved model identity. (IV.C, pp.6,8). As of 2023; original author research/account. ^f1
- The theorem assumes a malicious server and "semi-honest client", using an underlying secure-inference functionality. Its parameter game corrupts complete duplicate groups while other/public computations remain correct; treatment of threshold-tolerated public errors was not resolved in this reading. (V Theorem 1, p.8; IV.C, p.6). As of 2023; original author research/account. ^f2
- Public-sample calibration uses "50 group" tests per candidate size on six datasets, selecting 100 samples for its variance/cost tradeoff. This is accuracy calibration rather than a measured adaptive-provider detection experiment. (VI.A, p.10). As of 2023; original author research/account. ^f3
- For ResNet50 with 512 queries, five copies and 100 public samples, costs "per query sample" are 10.117 GiB, 5.173 LAN minutes and 8.678 WAN minutes. The SCIHE comparator is 3.988 LAN and 10.204 WAN minutes, so the measured speed advantage is link-dependent. (Table VI, p.12). As of 2023; original author research/account. ^f4

## Views

- Dong and colleagues argue their mix-and-check construction efficiently extends semi-honest inference to their malicious-server setting. Its statistical cheating guarantee is conditional on the protocol and threat model; controlled CPU/link benchmarks do not by themselves establish every-output production assurance. ^v1

## Summary

Fusion combines two-party secure inference with hidden public accuracy checks and duplicate-query consistency checks. Private queries are copied, mixed with labeled public samples and shuffled. The client then accepts only if sampled public accuracy clears a threshold and duplicates agree. This tests sampled quality and consistency under the construction’s assumptions, rather than proving the identity of a separately enrolled approved model.

The formal statement addresses a malicious server with a semi-honest client using an underlying secure-inference functionality (§V). The supporting parameter game has a specific corruption model. This reading did not resolve how that game relates to public errors allowed by the practical accuracy threshold, so the limitation remains explicit. The selection of 100 public samples comes from repeated accuracy-variance calibration on six datasets (§VI.A), not a measured adaptive-provider cheating trial.

The ResNet50 benchmark amortizes a batch of 512 queries with five copies each. Its 10.117 GiB communication and 8.678 WAN minutes per query improve on the listed SCIHE WAN comparator, while its 5.173 LAN minutes exceed the comparator’s 3.988 (Table VI). Efficiency and inference-assurance claims therefore require their units, link conditions and threat assumptions.

## Key numbers

- 100 public samples selected through 50-group calibration tests on six datasets (§VI.A).
- ResNet50 per query: 10.117 GiB, 5.173 LAN min, 8.678 WAN min at R=512/B=5/T=100 (Table VI).

## Methods and limits

- Controlled Xeon/link environment and specific semi-honest-client hybrid model; no independent replication.
- Conditional statistical bounds and public-accuracy calibration are not measured adaptive attack failure rates.
