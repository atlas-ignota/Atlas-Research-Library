---
type: "source"
kind: "paper"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security"]
topics: ["On-device model recovery, reuse and protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "TZ-LLM: Protecting On-Device Large Language Models with Arm TrustZone"
author: ["Wang, Xunjie", "Shi, Jiacheng", "Zhao, Zihan", "Yu, Yang", "Hua, Zhichao", "Gu, Jinyu"]
issued: "2025-11-17"
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.13717"
arxiv: "2511.13717"
license: "CC BY 4.0"
---

# TZ-LLM: Protecting On-Device Large Language Models with Arm TrustZone

**Provenance.** Primary EuroSys 2026 manuscript, arXiv v1 dated 2025-11-17, read directly with particular attention to threat model and performance baselines. Helper-verified bibliography describes arXiv; DOI printed in paper: 10.1145/3767295.3769334. Found through the 2026 MoAI systematization.

**Who is behind it.** Shanghai Jiao Tong University systems researchers, acknowledging NSFC and CCF-Huawei support. They design and benchmark their own TrustZone/NPU implementation. Architectural security analysis is not an independently observed resistance test against model extraction.

## Facts

- The testbed is Orange Pi 5 Plus/RK3588, 16GB RAM, NVMe SSD and a three-core NPU, using OpenHarmony and llama.cpp (§7). The four 8-bit models are TinyLlama-1.1B, Qwen2.5-3B, Phi-3-3.8B and Llama-3-8B, with "1.0 GB, 3.3 GB, 3.7 GB, and 7.9 GB, respectively" (§7, Models and deployment). Capabilities are generative language tasks, evaluated with UltraChat, PersonaChat and DroidTask. Original experimental setup, as of manuscript. ^f1
- For each model/benchmark pair, geometric-mean TTFT has "5.2%∼28.3% slowdown" against REE-LLM-Flash (§7.1.1). This comparator also uses pipelined restoration from flash, without the TEE protection. Original measured result; not overhead against a fully preloaded model. ^f2
- Against REE-LLM-Memory, the same paragraph reports "2.5×∼3.7× overhead on UltraChat" and "8.1%∼21.2% overhead on PersonaChat and DroidTask" (§7.1.1). These are source-stated overheads with different prompt workloads, not interchangeable endpoints. Original result. ^f3
- Decoding is "1.3%∼4.9% slowdown" relative to REE-LLM (§7.1.2), measured with 128 input and 64 output tokens; the paper says memory/flash baselines have the same decoding speed. Original result. ^f4
- TrustZone "does not enforce memory encryption" (§3.1). Physical memory attacks, side channels and cryptographic attacks are excluded; the TEE OS, inference framework, trusted NPU driver, monitor and hardware are trusted. This is an explicit threat-boundary limitation, as of manuscript. ^f5

## Views

- Wang and colleagues argue that pipelined restoration plus a minimal trusted NPU data-plane driver can support complete local LLM execution without exposing parameters, activations or KV cache to a compromised rich OS. That confidentiality argument is conditional on the trusted hardware/software boundary and exclusions above. ^v1

## Summary

TZ-LLM brings complete-model protected execution to a substantially larger model class than older mobile CNN demonstrations. It keeps LLM inference and secure NPU jobs within a TrustZone boundary, restores encrypted parameters on demand, and shares accelerator access through split drivers. The implementation is an actual Arm board/NPU system, rather than an emulated enclave on a desktop GPU.

Its main performance contribution is reducing loading and decryption stalls while limiting trusted-driver complexity. The small headline overhead depends on comparison with an unprotected system that also streams/restores from flash. Against already resident weights, short prompts can pay much more for restoration; the UltraChat figures are materially larger than the PersonaChat/DroidTask comparison. Decoding pays a separate and smaller overhead.

The security analysis considers compromised rich-OS software and DMA attempts. It excludes physical memory disclosure and side channels. Thus this is evidence for the feasibility/cost of one specific trusted execution design, not evidence that current Gemini Nano or Apple deployments use this boundary or have passed extraction testing.

## Methods and limits

Four quantized public LLMs on one board/OS/NPU stack; vendor adoption unestablished. Primary §7.1 comparator names govern the numbers. No exploitation or inference reproduced in this library run.

## Versions and access

- Published DOI: https://doi.org/10.1145/3767295.3769334
- Paper explicitly grants CC BY 4.0.
- TZ-LLM - Complete model protection with TrustZone - Full text
