---
type: "source"
kind: "paper"
title: "Lightweight CNN Model Hashing with Higher-Order Statistics and Chaotic Mapping for Piracy Detection and Tamper Localization"
author: ["Yang, Kunming","Chen, Ling"]
issued: "2025-10-31"
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.27127"
arxiv: "2510.27127"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Lightweight CNN Model Hashing with Higher-Order Statistics and Chaotic Mapping for Piracy Detection and Tamper Localization

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Lightweight CNN Model Hashing - Piracy Detection and Tamper Localization.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: arXiv v1 HTML. The initial prescribed bibliography lookup failed with HTTP 429/503; a serial retry later in this run succeeded.

**Who is behind it.** Southwest University electronic/information engineering; Chen additionally State Key Laboratory of Integrated Chips and Systems, Shanghai. Grants CSTB2024NSCQ-MSX0428, KJQN202300207, SKLICS-G202503 disclosed. Authors evaluate own method.

## Facts

- Experiments perturb eight CNNs with Gaussian noise; larger models use 450 blocks, MNIST-Net and LeNet use 100 blocks. Exact excerpt: "parameters were randomly perturbed using Gaussian noise" (5.4 Tamper Detection). As of 2025-10-31 v1. Original synthetic experiments. ^f1
- Localization metric divides correctly detected changed blocks by actually changed blocks; this is recall, not specificity. Exact excerpt: "actual number of tampered parameter blocks" (5.1.2, explanation following equation 11). As of 2025-10-31 v1. Original metric definition. ^f2

## Views

- Yang and Chen propose hashing for CNN piracy detection and tamper localization. The reported synthetic perturbation results do not establish robustness against adaptive model changes or operational LLM copying. ^v1

## Summary

The paper evaluates a model-hashing method on CNNs under synthetic parameter perturbations. The checked metric divides detected changed blocks by actually changed blocks, making it a recall-like localization measure rather than a direct estimate of specificity or total classification accuracy. The source’s original HTML tables were also checked for row/column alignment, and their numbering differs from the narrative references. This note avoids interpreting high localization percentages as broad protection against model theft: a detector must have a relevant reference and an observable suspect model, and the reported perturbation setup is not an independent adaptive attack study. The import read the method definition, evaluation passages, affiliations and funding, without reproducing experiments or inspecting artifacts. Its relevance is to candidate evidence of copying and modification under tested conditions, not prevention of copying or validated ownership assurance for general deployed LLMs.

## Key numbers

- Experiments perturb eight CNNs with Gaussian noise; larger models use 450 blocks, MNIST-Net and LeNet use 100 blocks. (see [[#^f1]]).

## Methods and limits

Read source header, affiliations/funding, metric definition and5.4; checked rows/cells in original structured HTML for Tables3-5. No replication or independent adversarial evaluation; CNN synthetic perturbations do not establish LLM deployment assurance.

## Source and versions

- https://arxiv.org/html/2510.27127v1
