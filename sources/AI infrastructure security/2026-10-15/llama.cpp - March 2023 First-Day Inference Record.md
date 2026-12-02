---
type: source
kind: webpage
title: "llama.cpp: first-day README and initial release history, March 10, 2023"
author: ["Gerganov, Georgi"]
issued: 2023-03-10
publisher: "GitHub"
link: "https://github.com/ggml-org/llama.cpp/tree/73c6ed5e8784a20f89d51b1703a09bc690c68227"
accessed: 2026-10-15
license: "MIT (current project license, read separately)"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# llama.cpp: first-day inference record

**Provenance.** Read immutable March 10 README at `73c6ed5e8784a20f89d51b1703a09bc690c68227`, initial commit metadata and the [bounded first-day history API](https://api.github.com/repos/ggml-org/llama.cpp/commits?until=2023-03-11T00%3A00%3A00Z&per_page=100). The initial commit has no README; a later first-day snapshot is used deliberately. Original repository name was ggerganov/llama.cpp; current organization is ggml-org. Full text: llama.cpp - March 2023 First-Day Inference Record - Full text.

**Who is behind it.** Gerganov is the implementer, building on his ggml/whisper.cpp work. A developer demonstration with admitted correctness uncertainty, not independently repeated here. Present-day project capabilities are excluded from the March snapshot.

## Facts

- Initial commit `26c084662903ddaca19bef982831bfb0856e8257` says "Initial release"; its committer timestamp is 2023-03-10T18:56:40Z (GitHub commit API). The chosen README snapshot is 23:30:47Z that day. Original repository metadata; timestamps are commit records, not independently archived public push times. ^f1
- The dated README advertises "4-bit quantization support" and "Runs on the CPU" (Description). It cautions that quantized models run "only" on Apple Silicon at this point and says only 7B has been tested. Original developer account, 2023-03-10. ^f2
- The sample run reports "model size = 4017.27 MB", "ggml ctx size = 4529.34 MB" and "61.41 ms per token" (7B example log). Original developer measurement, March 10; the reciprocal is approximately 16.3 tokens/second for the reported predict phase, not an independently measured end-to-end service rate. ^f3
- The conversion code names "params.json" and "tokenizer.model" (initial commit, convert-pth-to-ggml.py, lines 38–40); the README lists tokenizer assets alongside weights and requires conversion before quantization/inference (Usage). Original implementation, March 10. ^f4
- Correctness remained provisional: "I don't know yet how much the quantization affects the quality of the generated text" (Limitations). Original caveat, March 10. ^f5

## Views

- Gerganov states the goal as "run the model using 4-bit quantization on a MacBook" (Description). The sample supports feasibility for the tested 7B configuration; larger-model support was still a future expectation. ^v1

## Summary

The first-day repository is a strong dated technical endpoint after LLaMA's public circulation on March 2–3: 4-bit 7B inference on Apple hardware existed by March 10, about seven to eight calendar days later. It includes actual generated text and an execution log, rather than merely announcing future compatibility. [[LLaMA on a Personal Laptop - Simon Willison March 2023]] adds an independent user's report the following day. [[GPTQ-for-LLaMa - March 2023 Quantization and GPU Memory]] supplies an earlier, distinct GPU quantization/inference route; March 10 is not the first known low-bit LLaMA milestone.

The implementation was helped by substantial preparation: public Meta architecture/code, existing ggml work, a familiar CPU target and a complete tokenization/configuration pipeline. Weights had to be transformed into the runtime's expected tensor format. The demonstrated model occupied roughly 4GB on disk but the runtime allocated additional memory. Loading, prompt processing, sampling and decoding are different costs.

The date does not measure engineering time from stealing a checkpoint. Gerganov says he hacked the implementation in an evening, without stating when he obtained weights. Nor does this demonstrate faithful performance of the largest leaked model or universal ordinary-hardware support: x86 quantization was unfinished, larger checkpoints required tensor merging, and tokenizer/Unicode correctness remained uncertain. First output and reliably matching the developer's original model were not yet identical endpoints.

## Key numbers

- Initial release: March 10, 18:56:40 UTC; README snapshot: 23:30:47 UTC (API metadata).
- Sample: 4,017.27 MB model, 4,529.34 MB ggml context, 512 MB reported memory buffer, 61.41 ms/token predict phase (Description log). These are distinct printed quantities, not summed here as a verified peak-memory measurement.

## Methods and limits

Historical source snapshot and self-reported execution log. No reproduction, quantitative quality comparison, download duration or completed misuse was measured. Public commit history can be rewritten; it is corroborated here by contemporaneous independent reporting.
