---
type: "source"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI inference cost and energy"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Idle Consumer GPUs as a Complement to Enterprise Hardware for LLM Inference: Performance, Cost and Carbon Analysis"
author: ["Almeida, Aline Ribeiro de"]
issued: "2025-09-17"
publisher: "Proceedings of the 2025 6th International Artificial Intelligence and Blockchain Conference"
link: "http://dx.doi.org/10.1145/3775043.3775047"
doi: "10.1145/3775043.3775047"
---

# Idle Consumer GPUs as a Complement to Enterprise Hardware for LLM Inference: Performance, Cost and Carbon Analysis

**Provenance.** Found through a consumer-GPU serving search. Read the author's accepted manuscript, methodology and constraints, the linked repository README, and three single-4090 raw JSON records. DOI metadata verified by bib. Repository and manuscript are supporting artifacts of one work: https://github.com/IOG-Foundation/llm-inference-benchmarks . No full-text archive: the accepted manuscript says "It is posted here for your personal use. Not for redistribution." (first page), repeated in page footers. The public repository is separately Apache-2.0; that does not override the manuscript notice.

**Who is behind it.** Almeida lists io.net Foundation IOG Labs. Benchmarks ran on io.net using Render Network among GPU suppliers. The organization benefits from demand for decentralized/consumer GPU serving; the cost and carbon framing should be read with that commercial interest. Raw measured timing fields are more auditable than the promotional implications.

## Facts

- The method fixes "16-bit floating point precision (dtype float16)" (§2.2), vLLM 0.8.5 plus FlashInfer, using 200 ShareGPT requests per setting. As of the 2025 study; original protocol. These particular results are FP16, not 4-bit quantized inference. ^f1
- Single RTX 4090, Meta-Llama-3-8B-Instruct raw record dated 20250610-153417: "output_throughput": 1645.9488720423578, versus "total_token_throughput": 3325.2646043194222 (32-QPS JSON). Request throughput is 8.158156536603098/s. As of June 10, 2025; original raw measurements. The README's 3325.26 tokens/s combines input and output, not generated tokens alone. ^f2
- Single RTX 4090, DeepSeek-R1-Distill-Llama-8B: "output_throughput": 1460.28884846807; DeepSeek-R1-Distill-Qwen-7B: "output_throughput": 1572.287799314843 (respective 32-QPS JSONs, June 10). Same as-of; original measured aggregate generated-token rates. Neither is single-user streaming speed. ^f3
- Load generator records "request_rate": 32 and "max_concurrency": null in each record; the manuscript calls this "Unlimited concurrency" (§2.5). Same as-of; original configuration. This specifies admitted arrival load, not 32 simultaneous agents or 32 completed requests/s. Each run completed 200 requests. ^f4

## Views

- Almeida argues consumer GPUs complement enterprise hardware for latency-tolerant or cost-sensitive workloads, with tensor-parallel communication limiting scaling (§§3–5). The reasoning uses fixed model configurations and provider-specific rental assumptions; no probability or general capability inference is supplied. ^v1

## Summary

The work measures the same FP16 models on H100 and RTX 4090 configurations, including single consumer cards for 1.5B, 7B and 8B models and multiple cards for larger models. It supplies workload and latency records rather than an agent benchmark. Requests use a fixed ShareGPT sample at several Poisson arrival rates; inference client and server are co-located.

The raw data resolve a consequential denominator issue. At the 32-request/s offered load, the single-4090 Llama-3-8B run produces about 1,646 output tokens/s in aggregate, whereas the README table's roughly 3,325 counts input plus output. Actual completed request throughput is about 8.16/s. The R1-distilled 8B and 7B models produce about 1,460 and 1,572 output tokens/s respectively (raw JSONs; f2–f3). These high batched rates coexist with much lower per-stream generation rates.

This supplies a reproducible serving-capacity lead for small local models, while leaving agent-task performance unmeasured. It does not count separately running autonomous agents; sessions can wait for tools, prefill long histories or generate long reasoning chains unlike these short sampled requests. The cost and carbon conclusions depend on rental prices, utilization and estimated energy boundaries and are not needed to preserve the core throughput evidence.

## Key numbers

| Single RTX 4090, FP16, offered 32 requests/s | Generated tokens/s, aggregate | Completed requests/s | Mean TPOT, ms |
|---|---:|---:|---:|
| Meta-Llama-3-8B-Instruct | 1645.95 | 8.158 | 46.307 |
| DeepSeek-R1-Distill-Llama-8B | 1460.29 | 6.833 | 45.878 |
| DeepSeek-R1-Distill-Qwen-7B | 1572.29 | 7.214 | 41.920 |

All cells read from the corresponding raw JSON fields, not reconstructed from PDF table extraction. Raw paths are results/vllm_200prompts32qps_{model}_sharegpt_1xNVIDIA-GeForce-RTX-4090.json under the linked repository. Each is a 200-request run, dated June 10, 2025. No interval across repeated runs is provided for these totals.

## Methods and limits

- RTX 4090 hardware has 24 GB VRAM; all selected models are 7B/8B FP16 with tensor parallelism one. Full model/context configuration is less completely recorded in JSON than in the reproduction instructions.
- No concurrency cap is different from a measured steady-state agent population. Offered QPS, completed requests/s, aggregate output tokens/s and per-request TPOT are distinct.
- Short benchmark runs, co-located client, no real tool actions, and no quantized agent-quality comparison. Results should not be pasted onto a 32B 4-bit agent or long-context workload.
