---
type: source
kind: webpage
title: "miqu-1-70b-sf — dequantized PyTorch conversion"
author: ["152334H"]
issued: 2024-01-30
publisher: "Hugging Face"
link: "https://huggingface.co/152334H/miqu-1-70b-sf"
accessed: 2026-10-15
license: "MIT as asserted in historical model card; not verification of rights to original weights"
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

# miqu PyTorch conversion

**Provenance.** Read original January 30 README/config at commit `a00b36a3168600cead527254ef46a2b74185c292`, plus hub history. The readable historical files were retrieved separately because the current HTML extraction is dominated by dynamically embedded metadata. No model weights were downloaded or executed.

**Who is behind it.** Pseudonymous converter 152334H, describing and demonstrating their own artifact. Competent technical first-person evidence, without independent replication or a complete validation suite. Model-card licensing is a publisher assertion.

## Facts

- The README describes the work as "dequantised from q5 to f16 && transposed to pytorch" (opening). Original conversion report, January 30, 2024. This does not recover original higher-precision information lost during quantization. ^f1
- The opening says tensor "shapes have been rotated less wrongly" than in an earlier linked conversion. Original author claim, January 30; it documents an implementation/layout issue rather than a training requirement. ^f2
- Historical usage loads `LlamaForCausalLM` and the public `NousResearch/Llama-2-7b-hf` tokenizer; config specifies llama architecture and RoPE theta 1,000,000 (Usage/config). Original implementation record, January 30. The example warns "you may need many gpus for this"; the F16 route is not the low-memory GGUF route. ^f3
- The README prints generated text from both the PyTorch conversion and original llama.cpp Q5 run, saying they "roughly (but not entirely)" match (Result). Original reported independent inference, January 30; no numerical equivalence/throughput test. ^f4
- Hub metadata places the PyTorch upload at 2024-01-30T15:42:15Z and this README at 15:42:49Z; tokenizer upload follows at 20:16:33Z (repository history). Original artifact metadata, about 99.1 hours after first public Q2. ^f5

## Views

- The converter considers the two output examples similar enough to demonstrate a working conversion, while expressly acknowledging mismatch. This supports basic inference, not lossless reconstruction or quality parity. ^v1

## Summary

By January 30 an independent developer had transformed the leaked quantized model into a PyTorch-compatible representation and published generated text. This gives a stronger execution endpoint than merely finding a file upload. It is about four days after the first public Q2 file, and about 41 hours after the Q5 source file used here. Actual time spent on receipt, conversion and debugging is unreported.

The conversion illustrates what architecture knowledge means operationally. Tensor orientation, tokenizer behavior, positional settings and library interfaces must line up with the checkpoint. Public Llama-family code and tokenization provided most of this infrastructure, but an earlier converter's tensor rotations still required correction. The resulting F16 artifact increased storage/memory needs without restoring the information already discarded by Q5 quantization.

PyTorch compatibility also made the checkpoint usable by familiar adaptation libraries, helping explain the rapid appearance of later fine-tunes. That is an enabling route, not proof this exact conversion was used by every derivative author. No training corpus is needed for the inference demonstration itself; subsequent fine-tuning requires data and additional compute. The source supplies neither a safety-removal metric nor completed harmful-task evidence.

## Key numbers

- PyTorch upload January 30, 15:42:15 UTC: 99.10 hours after Q2, 41.07 hours after Q5 publication.
- Historical config: 80 layers, 64 attention heads, 8 key/value heads, RoPE theta 1,000,000; these are configuration facts, not hardware or timing results.

## Methods and limits

Immutable README/config plus upload history and printed outputs. No reproduction, hash-based provenance proof of original precision, systematic output matching or measured optimization duration.
