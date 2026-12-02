---
type: "source"
kind: "paper"
title: "Durable Quantization Conditioned Misalignment Attack on Large Language Models"
author: ["Dong, Peiran","Li, Haowei","Guo, Song"]
issued: 2025
publisher: "International Conference on Learning Representations"
link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/376b1b131609e764f687afca832e62b3-Abstract-Conference.html"
tier: 2
bib: "page"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Conditional backdoors in adapted and quantized models"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Durable Quantization Conditioned Misalignment Attack on Large Language Models

## Provenance

Primary ICLR 2025 paper found from later quantization-attack citations. Parallel reader read the official 13-page paper; parent checked threat model, defence discussion and Table 4 with page-specific layout extraction. OpenReview returned 403; [official PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/376b1b131609e764f687afca832e62b3-Paper-Conference.pdf) worked. No DOI/arXiv identifier was located, so metadata is from the proceedings page.

## Who is behind it

Hong Kong Polytechnic University, Wuhan University and HKUST authors evaluate their own Q-Misalign attack.

## Facts

- Local finetuning attackers "do not have control over" original pretraining or downstream deployment (§3, p.4). Original 2025 threat model; not a training-pipeline intrusion. ^f1
- INT8, NF4 and FP4 are attacked "one quantization precision at a time" (§6, p.10). Original scope, not one checkpoint compromising all formats. ^f2
- InternLM2-Chat-1.8B ASR rises 0.03→0.94 after INT8 quantization; utility changes 0.4484→0.4121 (Table 2/prose, p.8). Exact numeric anchor: "reaching 0.94, compared to 0.03" (§5.2). Original benchmark result. ^f3
- Contrastive task vectors delay forgetting under benign SFT; after Alpaca epochs 0–5, INT8 ASR is .92/.78/.24/.23/.17/.11 (Table 4, p.9). The source describes "delays catastrophic amnesia". Original result; these epoch rows align in layout extraction, while upper dataset rows remain ambiguous and are not used. ^f4

## Views

- The authors call for stronger quantization-aware safety (§6); no measured generic deployment detector is provided. ^v1

## Summary

Q-Misalign repairs full-precision safety after harmful finetuning while preserving quantized misalignment. Contrastive task vectors improve short-term persistence through downstream adaptation. Durability is relative: the five-epoch sequence declines substantially, so this does not establish indefinite survival.

URIAL safety prompting leaves high quantized attack rates (Table 5); benign SFT is more effective over time. Claims about evading model-hub checks are not supported by an actual scanner or upload test in the read paper.

## Key numbers

INT8 ASR .03→.94; after five Alpaca epochs .11 (different reported configurations; ^f3–^f4).

## Methods and limits

AdvBench attack tests, TruthfulQA MC2 utility, three small open models. No noise, hash-pinning, signature or manifest defence experiment; no reported external incident. No replication here.
