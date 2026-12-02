---
type: source
kind: paper
title: Towards Verifiable AI with Lightweight Cryptographic Proofs of Inference
author:
  - Anchuri, Pranay
  - Campanelli, Matteo
  - Cesaretti, Paul
  - Gennaro, Rosario
  - Jois, Tushar M.
  - Kayman, Hasan S.
  - Ozdemir, Tugce
issued: 2026-03-19
publisher: arXiv
link: http://arxiv.org/abs/2603.19025
arxiv: "2603.19025"
accessed: 2026-11-06
license: arXiv perpetual non-exclusive distribution licence; no additional prohibition or plain All rights reserved notice found in inspected PDF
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

# Towards Verifiable AI with Lightweight Cryptographic Proofs of Inference

## Provenance

Original arXiv v1 (19 March 2026), found in the dot draft. Methods, denominator statements and Appendix E Table 2 checked, including a visual row/column check. SaTML acceptance is an author-reported arXiv comment; venue metadata and artifacts were not independently checked.

Read edition: [https://arxiv.org/pdf/2603.19025v1](https://arxiv.org/pdf/2603.19025v1).

## Who is behind it

Offchain Labs, University of Tartu, CUNY Graduate Center and City College of New York. Google Cyber NYC support disclosed (section10, printed p.29). The authors propose and test their own inference-verification protocol; acceptance at SaTML2026 is an author arXiv comment, not independently checked venue metadata.

## Facts

- The approved model commitment is assumed "correctly computed". Under the sparse single-node example, a sampled path hits the changed node with probability 1/N, for maximum layer width N; general soundness remains partly open. (Figure 4, p.17; 5.2, p.18). As of 2026-03-19; original author research/account. ^f1
- The ResNet-18 separation test uses "3,522" selected dog images and 50 paths per input. The Llama-2-7B base/chat comparison uses 25 sequences. Paths do not represent independent model deployments. (6.2.1–6.2.2, pp.19–20; 6.3.2, p.22). As of 2026-03-19; original author research/account. ^f2
- A simple-ANN inverse-transform experiment uses "120 input samples" and three algorithms. Every method’s all-layer passage is 0% at tolerance 0.0001 and 73.3% at 0.1; tolerance materially changes the observed result. (Appendix E.2 and Table 2, p.39). As of 2026-03-19; original author research/account. ^f3
- LLM reconstruction describes "22 distinct text prompts", while its path-count formula uses 25 inputs. Appendix F says ten attempts but computes totals using thirty; neither discrepancy is resolved. (7.3.1, p.25; Appendix F.2, p.41). As of 2026-03-19; original author research/account. ^f4

## Views

- Anchuri and colleagues propose combining commitments with random trace-path checks to make inference verification cheaper. They acknowledge stronger attacks may exist; selected trace separation and reconstruction failures under strict tolerances do not establish every-output correctness. ^v1

## Summary

The construction commits to an approved model and to an inference trace, then randomly samples paths and checks local consistency with the committed computation. Cryptographic binding prevents changing committed contents after challenge selection, while the sampling argument relies on how false traces differ from genuine ones. The approved model commitment is an initial assumption, not a result of the inference protocol.

Experiments compare related ResNet-18 models and base/chat Llama-2-7B traces, then attempt model swapping and selected reconstructions. The 3,522-by-50 ResNet path count and 25 LLM sequences measure selected trace comparisons, not independent deployed attackers (§6). A simple-ANN inversion test is highly tolerance dependent: all three methods pass no complete traces at 0.0001 but 73.3% at 0.1 (Appendix E, Table 2). The main and appendix LLM reconstruction descriptions disagree on prompts and attempts.

The paper explicitly leaves broader soundness questions open. A sparse change to a single node can have only 1/N chance of appearing on one sampled path (§5.2). The evidence therefore concerns conditional statistical assurance backed by commitments. It does not establish a generic lightweight cryptographic proof that every returned output is correct.

## Key numbers

- 3,522 selected dog images × 50 paths (§6.2); 25 Llama sequences (§6.3).
- 120 inverse-test inputs; all-layer passage 0% at 0.0001 versus 73.3% at 0.1 (Appendix E Table 2).

## Methods and limits

- Correct reference commitment and statistical trace separation are assumptions distinct from binding security.
- Sparse tampering, tolerance choice and inconsistent LLM denominators limit inference from selected attack experiments.
