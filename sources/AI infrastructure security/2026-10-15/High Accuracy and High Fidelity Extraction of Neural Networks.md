---
type: "source"
kind: "paper"
title: "High Accuracy and High Fidelity Extraction of Neural Networks"
author: ["Jagielski, Matthew","Carlini, Nicholas","Berthelot, David","Kurakin, Alex","Papernot, Nicolas"]
issued: "2019-09-03"
version: "USENIX Security 2020 proceedings, pp. 1345–1362"
arxiv: "1909.01838"
link: "https://arxiv.org/abs/1909.01838"
original: "https://www.usenix.org/system/files/sec20-jagielski.pdf"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
publisher: "arXiv"
edition-url: "https://www.usenix.org/system/files/sec20-jagielski.pdf"
read-edition-publisher: "USENIX Association"
---

# High Accuracy and High Fidelity Extraction of Neural Networks

**Provenance.** Imported from Escher’s dot draft (Output Restriction 2020 - Capability Transfer Is Not Weight Recovery.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://www.usenix.org/system/files/sec20-jagielski.pdf); remaining draft material was retained under the two-fact import rule, without independent replication. Bibliography verifies the 2019 arXiv identity; the passages checked are the final USENIX Security 2020 edition.

## Who is behind it

Northeastern/Google researchers: ML-security expertise, publication and commercial-security incentives.

## Facts

- With approximately 130,000 ImageNet queries, a ResNet-v2-200 student using five label/score pairs achieved 85.00% top-five accuracy, versus 83.50% from dataset labels and 84.81% from full probabilities (Table 2, p.1351: "top 5 probabilities"). This is utility, not recovered weights. As of 2026-10-15; original source account/analysis. ^f1
- Separately, CIFAR10 semi-supervised extraction achieved 87.98% accuracy with 250 queries, versus 86.51% for fully supervised extraction with 4,000 (Table 3: "250 Queries"; "4000 Queries"). The former also had all 50,000 training images without labels (§4.2). As of 2026-10-15; original source account/analysis. ^f2

## Views

Authors distinguish useful task performance from matching the original model (§3). Their direct-recovery branch needs stronger access (§6.1); its failure under output restrictions does not establish blocked capability transfer (§8). ^v1

## Summary

The paper separates extraction that reproduces useful task performance from extraction that faithfully copies the target function or parameters. Its classifier experiments show useful transfer even when only the five highest label probabilities are exposed, and demonstrate that plentiful unlabeled task data can make semi-supervised extraction query efficient; these results do not identify a universal output restriction that blocks capability transfer.

## Key numbers

Approximately 130,000 ImageNet queries and 85.00% top-five accuracy (Table 2; f1); CIFAR10 87.98% with 250 queries and additional unlabeled data (Table 3; f2).

## Methods and limits

Laboratory classifiers, not live throttled APIs or frontier LLMs. CIFAR10 used five trials per method and per-trial medians over 20 checkpoints (§4.2); cross-trial aggregation is unspecified. No byte-rate safety threshold was tested.
