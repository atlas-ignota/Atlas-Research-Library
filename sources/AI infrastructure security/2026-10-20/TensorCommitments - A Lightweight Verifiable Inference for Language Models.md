---
type: "source"
kind: "paper"
title: "TensorCommitments: A Lightweight Verifiable Inference for Language Models"
author: ["Baser, Oguzhan","Sadeghi, Elahe","Wang, Eric","Vergauwen, Nico","Kazemian, Sam","Kang, Hong","Chinchali, Sandeep P.","Vishwanath, Sriram"]
issued: "2026-02-13"
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.12630"
arxiv: "2602.12630"
original: "https://arxiv.org/html/2602.12630v2"
version: "Read v2 dated 2026-10-01; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Verifiable LLM inference protocols and checking assumptions"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# TensorCommitments: A Lightweight Verifiable Inference for Language Models

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/TensorCommitments - A Lightweight Verifiable Inference for Language Models.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/abs/2602.12630v2); this is a source reading, without experimental replication.

## Who is behind it

University/Theseus AI Labs authors evaluate their own method; Theseus partly funded it. Read v2 main text and relevant appendices; PDF text cross-checked, screenshots failed. No artifacts or replication.

## Facts

- The protocol assumes a trusted entity generates public parameters and publishes the model and data; the verifier receives a signed model, while setup trapdoors remain hidden. Exact excerpt: "The Trusted Entity runs a one-time procedure" (section 3 Problem Statement, three entities). As of 2026-10-01. Original protocol assumptions and roles. ^f1
- The authors acknowledge the scheme is not fully zero knowledge and requires a prover-side GPU with full activation access. Exact excerpt: "not full zero-knowledge TC" (section 5 Experiments, final Limitations paragraph). As of 2026-10-01. Original authors' stated limitations. ^f2

## Views

- The authors argue tensor-native commitments, Terkle trees and selective checking of important layers reduce verifier computation and improve detection on their selected attacks. ^v1

## Summary

TensorCommitments organizes committed activation tensors using multivariate polynomials and a tree structure, allowing a lightweight verifier to request openings at selected locations. The design assumes trusted setup, hidden trapdoors and a signed model available to the verifier. A layer-selection strategy allocates limited checks to blocks considered important for the output. The paper reports efficiency and robustness benefits against selected baselines, but those performance tables were not independently aligned here. The authors expressly acknowledge that the system is not fully zero knowledge and requires a GPU prover with access to full activations. Those documented assumptions should remain distinct from broader claims of complete inference correctness.

## Methods and limits

arXiv v2 byline/date/licence; abstract, introduction, section 3 assumptions/roles, selected method text, section 5 limitations and section 7 acknowledgment.

Pinned v2, author evaluation partly funded by Theseus AI Labs. Commitment/inference soundness proof not independently audited. Table 1 numeric alignment and floating-point encoding fidelity not verified. No artifacts run or implementation exploit demonstrated.

## Import checks and corrections

- Omit draft's product-divisibility/completeness-proof critique as unverified in this pass.
- Do not promote empirical attack detection to a general cryptographic soundness result.
- Theseus AI Labs funding explicitly stated in section 7; author affiliations include Texas Austin, Theseus, McGill and Georgia Tech.

**Full-text handling.** Tier 2; arXiv explicitly states CC BY 4.0.

## Source and versions

- https://arxiv.org/abs/2602.12630v2
- https://arxiv.org/html/2602.12630v2
