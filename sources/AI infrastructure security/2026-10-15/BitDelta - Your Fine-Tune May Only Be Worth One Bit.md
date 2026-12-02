---
type: source
kind: paper
title: "BitDelta: Your Fine-Tune May Only Be Worth One Bit"
author: ["Liu, James", "Xiao, Guangxuan", "Li, Kai", "Lee, Jason D.", "Han, Song", "Dao, Tri", "Cai, Tianle"]
issued: 2024-02-15
publisher: "arXiv"
link: "https://arxiv.org/abs/2402.10193"
arxiv: "2402.10193"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# BitDelta: Your Fine-Tune May Only Be Worth One Bit

**Provenance.** Found through delta-compression searches; read arXiv v3 (October 13, 2024), §§1–4, Tables 1/5/10 and funding disclosure with a parallel reader. Bibliography verified with bib. NeurIPS 2024 version is the same work. BitDelta - Your Fine-Tune May Only Be Worth One Bit - Full text.

**Who is behind it.** MIT, Princeton, NVIDIA and Together AI researchers. A contribution was partly made while consulting for Together AI. Support: Together AI, MyShell AI, NSF, MIT-IBM Watson AI Lab and MIT Amazon Science Hub. The work promotes efficient model serving; no adversarial extraction or dangerous-capability validation is performed.

## Facts

- Table 5 reports Llama 2-7B full-model size 13.48 GB and compressed delta "1.24 GB", a 10.87× reduction. It also reports 2.09 GB for 13B, 8.95 GB for 70B and 1.30 GB for Mistral-7B. Original storage accounting, v3; it does not imply a megabyte-size general 7B delta. ^f1
- The Table 5 caption says "We can further compress the embedding and LM head layers" but leaves that to future work. Original implementation scope, same edition: transformer-block delta binarization does not make every component a one-bit value. ^f2
- Table 1's "GSM8K" column gives base Llama 2-7B 13.57%, original chat fine-tune 22.74%, and BitDelta 20.24%; MT-Bench is 6.56 original versus 6.47 compressed. Original evaluation, same edition; the compressed representation retains much, but not all, of this particular fine-tune's gain. ^f3
- OpenChat 3.5's "GSM8K" result falls from 68.84% to 57.70% after BitDelta (Table 10). Original, same edition; this counterexample qualifies the abstract's broad minimal-degradation language. ^f4

## Views

- Liu et al. argue that post-training deltas contain substantial redundancy and that shared bases plus compressed deltas can reduce multi-tenant storage and serving costs (§§1,3.3). Their experiments support achievable compression in tested families; they do not prove information-theoretic optimality. ^v1

## Summary

BitDelta compresses the difference between a pretrained checkpoint and its fully fine-tuned descendant. This differs from quantizing an entire model: the recipient must already possess the compatible base. Source-side compression also starts with access to both complete checkpoints. It preserves the signs of transformer-block weight differences, together with per-matrix scale factors calibrated against the original fine-tune's logits.

This matters to a capability-egress argument because the object that must cross the boundary can be the incremental delta rather than a complete checkpoint. The paper directly pairs reported delta storage with benchmark outcomes. For the 7B chat example, the compressed model preserves a sizable share of the math improvement and nearly the original instruction-following score. Nevertheless, its actual reported delta remains over a gigabyte. Dividing parameter count by eight would understate this implementation's storage because some layers are not compressed.

The paper also finds that approximating the fully trained delta with a low-rank SVD can work worse than sign quantization at comparable memory (§4.2/Table 1). A fine-tune that was trained densely is therefore not automatically representable by an equally effective very small LoRA.

Results vary across fine-tunes and metrics; the OpenChat math loss is material. No result measures acquisition of a specified harmful capability or transfer between unrelated pretrained families. These are demonstrated sufficient payloads for approximate reconstruction conditional on a shared base, not defender-useful lower bounds on what any capable recipient must receive.

## Key numbers

- Reported deltas: 1.24/2.09/8.95 GB for Llama 2 7B/13B/70B; compression factors 10.87/12.45/15.41× (Table 5; ^f1).
- Base→compressed→original fine-tune GSM8K: 13.57→20.24→22.74% (Table 1; ^f3).
- OpenChat loss: 11.14 percentage points, calculated from 68.84−57.70 (Table 10; ^f4).

## Methods and limits

Calibration uses 800 C4 sequences of 128 tokens (§4.1); those examples are source-side calibration data, not a measurement of the final transmitted payload. Evaluations use standard language-model benchmarks, including a model-judged MT-Bench score. Compatible base weights and architecture are assumed; storage estimates do not establish a minimum encoding or a minimum safe egress quota.
