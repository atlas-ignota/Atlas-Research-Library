---
type: source
kind: paper
title: "ComPEFT: Compression for Communicating Parameter Efficient Updates via Sparsification and Quantization"
author: ["Yadav, Prateek", "Choshen, Leshem", "Raffel, Colin", "Bansal, Mohit"]
issued: 2023-11-22
publisher: "arXiv"
link: "https://arxiv.org/abs/2311.13171"
arxiv: "2311.13171"
accessed: 2026-10-15
license: "arXiv.org perpetual non-exclusive license (v2 listing)"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ComPEFT: Compression for Communicating Parameter Efficient Updates via Sparsification and Quantization

**Provenance.** Followed BitDelta's PEFT-compression citation and an IBM Research listing. Read arXiv v2, August 9, 2025, §§2–3, Table 3 (Figure 4 in HTML), Table 1 and Appendix A with a parallel reader; checked the PDF. Bibliography verified with bib. The PDF identifies publication in Transactions on Machine Learning Research, April 2025; [the linked reviewed version](https://openreview.net/forum?id=CovLQwu611) is the same work, but its landing page returned a browser challenge.

**Who is behind it.** UNC-Chapel Hill, MIT/MIT-IBM Watson AI Lab, University of Toronto and Vector Institute researchers. This is the authors' own compression method, studied for efficient communication, swapping and composition of expert adapters. No security certification or dangerous-task evaluation is claimed. No separate funding claim was verified in the sections read.

## Facts

- The reported storage values "assume Golomb coding" (§2.2). Original accounting assumption, v2: sizes use the sparse ternary vector's encoding cost, rather than an independently measured complete serialized file including all metadata. ^f1
- Table 3 (Figure 4 in HTML), labelled "Storage Size in MB", gives T5-base IA³ seven-task GLUE average 81.3% at 0.25 MB before compression, and 80.0% at 0.01 MB afterward. T5-large: 86.2→85.9% and 0.66→0.04 MB. Original compression experiments, same edition. ^f2
- The same "LoRA" rows give T0-3B average 89.5% before and after compression, with storage 33.75→2.60 MB (Table 3 (Figure 4 in HTML)). Original, same edition; these compare compressed and original trained updates, not no-update recipient performance. ^f3
- Table 1's "Average" row gives LLaMA-65B QLoRA MMLU 59.29→63.45%, with 1.49→0.058 GB reported update storage, across eight training datasets. Original compression/evaluation of reused QLoRA checkpoints, same edition; 4.16 points is relative to the uncompressed trained adapters. ^f4

## Views

- Yadav et al. argue that stronger bases tend to support more compressible, more effective task updates (§3). This is a measured trend in their tested models, not a guarantee for an arbitrary capability or recipient. ^v1

## Summary

ComPEFT shows that even parameter-efficient updates can contain considerable redundancy. It takes an already trained adapter or task vector, retains a sparse subset of its signs, and replaces its magnitudes with a common scale selected on validation data. No further gradient training is required to compress an adapter. Recipient reconstruction assumes a shared compatible base model and the chosen representation.

The most striking small-size example is an IA³ update reported at 0.01 MB, with a 1.3-point loss against the original trained update on the seven-task GLUE average. A larger LoRA example retains its original average at 2.60 MB. These are evidence that useful task specialization can survive small incremental representations. They do not show how much capability these particular updates add relative to the unadapted recipient: the quoted table compares compressed and uncompressed trained modules.

Storage accounting matters. The headline sizes use an encoding model for positions, signs and a shared scalar. The paper also describes a less compact two-mask representation that is easier to compute with. A defender should therefore distinguish the paper's achievable encoding estimate from complete file sizes or bytes observed crossing a real monitored boundary. The 0.01 MB value is rounded and must not be presented as an exact 10,000-byte artifact.

The work extends to task composition and model merging and observes better compression behavior with stronger bases. None of its reported benchmarks demonstrates cyber or biological harm, newly acquired hazardous knowledge, or a lower bound on information needed by the strongest possible recipient. It supplies useful conditional compression points rather than a universal capability-per-byte conversion.

## Key numbers

- IA³/T5-base: 0.25→0.01 MB; GLUE 81.3→80.0% (Table 3 (Figure 4 in HTML); ^f2).
- LoRA/T0-3B: 33.75→2.60 MB; GLUE 89.5→89.5% (Table 3 (Figure 4 in HTML); ^f3).
- LLaMA-65B: 1.49→0.058 GB average adapter storage; MMLU 59.29→63.45% (Table 1; ^f4).

## Methods and limits

Storage follows stated entropy/Golomb-coding assumptions; validation selection and base-model availability are prerequisites. Rounded per-task averages conceal varying compression and score changes. The authors note limits on model/task coverage and larger IA³ losses for bases with weak zero-shot performance (Appendix A/C.7). Compression of an existing fine-tune is distinct from distilling a stronger model into an unrelated recipient.
