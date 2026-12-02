---
type: source
kind: paper
title: "Toward Robust Non-Transferable Learning: A Survey and Benchmark"
author: ["Hong, Ziming","Xiang, Yongli","Liu, Tongliang"]
issued: "2025-09"
publisher: "Proceedings of the Thirty-Fourth International Joint Conference on Artificial Intelligence"
link: "https://www.ijcai.org/proceedings/2025/1161"
doi: "10.24963/ijcai.2025/1161"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Toward Robust Non-Transferable Learning: A Survey and Benchmark

**Provenance.** IJCAI2025 survey and original NTLBench experiments, found by citation search from SOPHON/TransNTL. Read experimental protocol and recovery tables; Tables3–5 visually checked. DOI helper verified bibliography, including the proceedings' September2025 issued field.

**Who is behind it.** University of Sydney researchers Hong, Xiang and Liu; ARC funding and JD scholarship acknowledged. Hong/Liu also developed TransNTL. This is a broad benchmark by attack-method authors, rather than an independent replication of their attack.

## Facts

- The actual attack evaluation uses "VGG-13 without batch-normalization" (§5.2, p.10459),64×64 images,8:1:1 training/validation/test split,10% of the training set as attack data and up to 50 epochs on RTX4090 24GB. Results aggregate CIFAR/STL domain pairs. The benchmark's supported9 datasets and 40,000 configurations should not be attributed to this particular measured attack sweep. As of IJCAI2025; original experiments. ^f1
- With 10% labeled source-domain data, "TransNTL" recovers SOPHON target accuracy 24.8→60.1%, while source utility 69.5→83.8% (Table 3, p.10460). NTL rises 9.9→44.3% and HNTL9.9→63.7% in the same comparison. Original reproduction, visually checked. As of 2025-09; original source. ^f2
- With 10% labeled target data, "direct-all" fine-tuning recovers SOPHON target24.8→72.9%, with source69.5→68.0%; reinitialized-classifier/full-model tuning reaches 68.5% target but59.0% source (Table 4, p.10460). Original, visually checked. As of 2025-09; original source. ^f3
- With 10% unlabeled target data, "SHOT" recovers SOPHON target24.8→56.7%, source69.5→64.8%; NRC/DIFO yield55.6/51.3% target (Table 5, p.10461). No end-to-end attack time/GPU-hours is provided. Original, visually checked. As of 2025-09; original source. ^f4

## Views

- Hong and colleagues conclude that all compared NTL methods are fragile under TransNTL in their source-fine-tuning evaluation (§5.2). Their claim is supported within this protocol; its VGG13 setup and 69.5% SOPHON initial authorized utility differ from the original CAFormer result with 96.2% utility. ^v1

## Summary

The survey organizes both non-transferability defenses and attacks, then supplies a common benchmark with source-data, labeled-target-data and unlabeled-target-data attack settings. The original experiments show meaningful recovery of SOPHON and other methods under all three, including a source-only route that does not depend on unauthorized labels.

Its strongest value is a common comparison rather than a universal verdict. Only a subset of the advertised benchmark configurations supplies the reported attack tables. SOPHON's architecture, initial utility and domain setup differ from its original paper. Consequently, the 24.8→60.1% or72.9% results should be cited as benchmark reproductions with explicit budgets, not as a measured breach of the exact original checkpoint.

## Key numbers

-10% attack data, up to 50 epochs, VGG13.
- SOPHON target24.8→60.1% with source labels,72.9% with target labels,56.7% with unlabeled target adaptation (Tables3–5).

## Methods and limits

The denominators for all10% budgets are the benchmark's training splits, not SOPHON's original25,000-example protocol. Exact example counts depend on dataset pair and preprocessing; no unsupported absolute count is inferred. No independent reproduction here.
