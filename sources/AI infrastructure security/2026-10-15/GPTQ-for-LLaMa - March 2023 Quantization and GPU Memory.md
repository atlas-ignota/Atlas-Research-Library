---
type: source
kind: webpage
title: "GPTQ-for-LLaMa — March 2023 quantization and consumer GPU memory record"
author: ["qwopqwop200"]
issued: 2023-03-06
publisher: "GitHub"
link: "https://github.com/qwopqwop200/GPTQ-for-LLaMa"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GPTQ-for-LLaMa: earlier than the laptop milestone

**Provenance.** Read bounded GitHub history through March 9, the minimal March 6 README, the substantive [March 8 README snapshot](https://github.com/qwopqwop200/GPTQ-for-LLaMa/blob/5d06a81ab78430394cb18a910ce608380d60b7ad/README.md), and the developer's [March 6 proposal/report](https://github.com/oobabooga/textgen/issues/177). This software applies the separately published GPTQ method; it is not the GPTQ research paper.

**Who is behind it.** Pseudonymous implementer adapting existing quantization research to LLaMA. Results and resource values are developer reports, not independently repeated benchmarks. The underlying quantizer, public LLaMA implementation and Transformers fork were substantial prior preparation.

## Facts

- The retained history starts March 6, 2023, at 14:10:45Z; the developer reports that day, "I've actually confirmed that this works well in LLaMa 7b" (#177 opening). He also says memory use of the low-bit CUDA kernel has not yet been tested. Original report: quantization/evaluation, not yet an established small-memory inference endpoint. ^f1
- The March 8 README says "All experiments were run on a single NVIDIA RTX3090" (Dependencies). It documents saved compressed-model generation with CUDA kernels (CUDA Kernels). Original developer implementation/report, by commit `5d06a81` at 2023-03-08T15:27:56Z. ^f2
- The same snapshot lists 4-bit 7B at 4,740 MiB and 13B at 8,410 MiB, compared with 13,940 MiB for FP16 7B (Memory Usage). Original reported GPU memory numbers, March 8; batch/context and peak-memory measurement procedure are not fully specified. ^f3
- Quantization itself has higher preparation requirements: "quantizing a LLaMa-13b model requires 42gb" of CPU memory (Result). Dependencies include a LLaMA-capable Transformers development fork, PyTorch, datasets and CUDA-extension compilation support. Original March 8 resource/software description. ^f4

## Views

- The implementer recommends 4-bit quantization and cautions that kernels optimized for larger OPT configurations may be suboptimal on smaller models or other GPUs (CUDA Kernels). No universal adequate-throughput threshold is claimed. ^v1

## Summary

This moves the documented GPU compression endpoint earlier than llama.cpp's March 10 laptop release. By March 6, about three to four calendar days after LLaMA's public circulation, the developer reported successful low-bit quantization/evaluation. By March 8, about five to six calendar days after circulation, a dated README supplied consumer-GPU experiment claims, compressed-model inference code and measured memory values.

Those are separate milestones. The March 6 opening expressly lacked a low-bit-kernel memory test, so the later small-memory figures cannot be backdated merely because the repository already existed. The March 8 snapshot's results are self-reported and do not supply a user download-to-first-token stopwatch or robust full-service throughput measurement.

The record also clarifies extra prerequisites. Quantizing from full weights required substantially more host RAM than subsequently running the compressed model required GPU memory. The process needed calibration/evaluation data, a working Transformers fork, compiled CUDA kernels and correct tensor/configuration conversion. Recipients of prequantized checkpoints could inherit this completed preparation, while a thief holding only an unfamiliar raw checkpoint could not assume it away.

Together with [[llama.cpp - March 2023 First-Day Inference Record]], this supplies two distinct ordinary-hardware routes. Neither establishes when its developer received files, whether that receipt was authorized, or the time to remove safety training from a closed frontier assistant.

## Key numbers

- March 6: quantization/evaluation report; March 8: dated consumer-GPU memory/inference documentation.
- March 8 table: 7B 4-bit 4,740 MiB; 13B 4-bit 8,410 MiB; FP16 7B 13,940 MiB.
- March 8 prose: 13B quantization requires 42GB CPU RAM; this is distinct from inference GPU memory.

## Methods and limits

Immutable README/history and contemporaneous creator report; no local reproduction. Reported memory use is workload-specific and not a general minimum. No measured receipt-to-quantization time, adequate-throughput threshold, safeguard-removal result or completed harm.
