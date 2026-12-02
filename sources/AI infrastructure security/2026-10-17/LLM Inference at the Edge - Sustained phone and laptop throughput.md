---
type: "source"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI inference cost and energy"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "LLM Inference at the Edge: Mobile, NPU, and GPU Performance Efficiency Trade-offs Under Sustained Load"
author: ["Tummalapalli, Pranay","Arayakandy, Sahil","Pal, Ritam","Kundan, Kautuk"]
issued: "2026-03-24"
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.23640"
doi: "10.48550/arXiv.2603.23640"
arxiv: "2603.23640"
license: "arXiv.org perpetual non-exclusive license"
---

# LLM Inference at the Edge: Mobile, NPU, and GPU Performance Efficiency Trade-offs Under Sustained Load

**Provenance.** Primary preprint found by searching for sustained phone inference. Read v1 and then the revised v2 HTML (2026-06-07), including methods, results and limits; checked v2 Tables 1–9 by structured rows/columns. This note uses v2: v1 and even the current abstract describe Android inference terminating, while v2 reports a successful tuned run. An initial bib call returned HTTP 429; a later sequential retry verified the bibliography and returned retracted: false. The experimental essay prompt is text addressed to a model and is omitted from the archive.

**Who is behind it.** All four authors list Conscious Engines. This is an organization-authored preprint evaluating stacks relevant to its personal-agent interests; no independent replication was read. Only one unit of each device was tested. Conclusions about always-on agents go beyond the paper's text-generation workload.

## Facts

- Model is "Qwen 2.5 1.5B" with "4-bit quantisation" (§3.1/model description); every stack uses a "2,048"-token context (Table 2). As of v2, June 2026; original protocol. Formats: GGUF Q4_0 on Pi/Hailo, q4f16_2 on Galaxy, MLX Q4_0 on iPhone, GPTQ Int4 on RTX 4050. ^f1
- One "258 tokens" prompt is repeated for "20 iterations" with a "1-second inter-iteration gap" (§§3.2,3.4). Same as-of; original method. Natural output lengths differ by platform (564–1,789 tokens); this is sustained decode, not tool use or an autonomy evaluation. ^f2
- Laptop RTX 4050 (6 GB VRAM), vLLM/CUDA, on battery: throughput "131.70" ± "2.87" tokens/s (Table 5); iPhone 16 Pro, MLX/Metal: sustained hot-state "23.67" ± "0.28" (Table 9). Same as-of; original decode measurements, table columns checked. The iPhone's all-iteration mean is separately 25.89 tokens/s (Table 7). ^f3
- Samsung Galaxy S24 Ultra, 12 GB RAM/Adreno 750, MLC-LLM: all-iteration throughput "10.83" ± "0.75" tokens/s (Table 8), plateau "10.38" ± "0.44" (Table 9). The successful v2 protocol holds the display "held off throughout the run" and sets the prefill chunk to "128 tokens" (§5.4). Same as-of; original constrained run. Mean prefill is 91,376 ms (Table 8), so decode rate alone greatly understates response latency. ^f4
- Raspberry Pi 5 (8 GB) plus Hailo-10H, hailo-ollama: "6.914" ± "0.003" tokens/s (Table 6), with 564 decoded tokens per iteration. Same as-of; original platform measurement. This is an accelerator-equipped Pi, not a phone or unaccelerated Pi. ^f5

## Views

- Tummalapalli and colleagues attribute sustained phone limitations to thermal management and framework configuration, stressing that these are "platform characterisations" rather than isolated hardware tests (§5.4). They recommend workload-dependent deployment (§5.3); confidence is qualitative and based on one short session per platform. ^v1

## Summary

This study compares repeated long-form generation by the same nominal 1.5B, 4-bit model on two phones, an RTX 4050 laptop and an accelerator-equipped Raspberry Pi. It provides unusually explicit warm-run and thermal conditions: resident weights, a discarded warm-up, repeated generation and one-second gaps. The laptop sustains about 132 decode tokens/s; the iPhone's hot-state rate is about 24; the tuned Galaxy plateau is about 10; the Pi/Hailo runs near 6.9 (Tables 5–9).

Edition control matters. The early paper and current abstract report Android hitting a frequency floor and stopping. Revised v2 instead bounds context, shrinks prefill chunks and turns off the display to complete 20 iterations. The working configuration has a long prefill latency. It is evidence for a particular achievable setup, rather than proof that default Android inference either invariably fails or sustains the quoted speed.

Nominally identical 4-bit precision still spans different quantizers, frameworks, token formatting and output lengths. Measurements therefore combine software and hardware. The power comparison is especially fragile: GPU telemetry, whole-system current measurement and phone fuel gauges cover different boundaries, a limitation the revised paper acknowledges. No task success, agent loop, concurrency sweep or hours-long reliability test accompanies these token rates.

## Key numbers

- Decode: RTX 4050 131.70; iPhone hot 23.67; Galaxy plateau 10.38; Pi/Hailo 6.914 tokens/s (f3–f5).
- Galaxy mean prefill 91.376 s, separate from decode (f4).
- One model/prompt; 20 iterations; 2,048-token context, not the model's native 32K context (f1–f2).

## Methods and limits

- Device/stack combinations and quantizers differ; tests are single-sequence repeated generation, with no measured number of concurrent agents.
- Table 5 labels power as system power, while §5.4 clarifies RTX telemetry is GPU-level; retain this scope conflict rather than deriving whole-machine efficiency.
- Battery-throttled laptop; no AC-powered ceiling. Session length cannot certify day-long stability or unattended agent effectiveness.
