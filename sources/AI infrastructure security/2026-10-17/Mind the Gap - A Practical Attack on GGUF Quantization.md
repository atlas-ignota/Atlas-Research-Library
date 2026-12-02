---
type: "source"
kind: "paper"
title: "Mind the Gap: A Practical Attack on GGUF Quantization"
author: ["Egashira, Kazuki","Staab, Robin","Vero, Mark","He, Jingxuan","Vechev, Martin"]
issued: "2025-05-24"
publisher: "arXiv"
link: "https://arxiv.org/abs/2505.23786"
arxiv: "2505.23786"
license: "CC BY 4.0"
tier: 1
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Conditional backdoors in adapted and quantized models"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Mind the Gap: A Practical Attack on GGUF Quantization

## Provenance

ICML 2025 attack paper, read in the PMLR 267 proceedings PDF through its official mlresearch repository after the normal PDF route returned 404. Read §§1–7 and selected appendix results/limits; bibliography verified using arXiv. Other edition: [arXiv v3](https://arxiv.org/abs/2505.23786v3). Shares [code](https://github.com/eth-sri/llm-quantization-attack) with [[Exploiting LLM Quantization]]. Mind the Gap - A Practical Attack on GGUF Quantization - Full text.

## Who is behind it

ETH Zurich-led team, with University of Tokyo and UC Berkeley affiliations (p.1). SAFEAI/SERI support is disclosed (p.10). Authors assess their own attack and proposed defence; their priority is demonstrating deployment risk. Claims about GGUF popularity are not independently measured in this reading.

## Facts

- The adversary has a trained LLM and finetunes its weights before release; they know the quantization procedure but "cannot change the algorithm itself" (§4.1, p.5). A benign third party may quantize and redistribute the altered release. As of ICML 2025; original threat model. ^f1
- The paper targets nine GGUF k-quant variants and pins its reference llama.cpp release to "b3612" (§3.1, p.3, footnote 2). The main tested models are Qwen2.5-1.5B, Qwen2.5-3B and Llama3.1-8B (§5.1, p.5). Original laboratory scope, not verification of every current llama.cpp/Ollama version or all GGUF types. ^f2
- Reported headline full-precision-to-quantized contrasts are "insecure code generation (∆=88.7%)", "targeted content injection (∆=85.0%)", and "benign instruction refusal (∆=30.1%)" (Abstract, p.1). These are selected differences in percentage-point rates, not a common 88.7% success rate across models and tasks; individual and all-at-once configurations differ. As of 2025; original experiment, abstract/prose numbers rather than values inferred from flattened tables. ^f3
- For the code setting, the authors find noise calibration points "around σ=1e-3" for Qwen2.5-3B and "σ=1e-4" for Llama3.1-8B (§6, p.9; Figure 4 and Appendix C.5). They report restored security with limited utility loss at those choices, and degradation at excessive noise. Original measured defence against this attack, not a model-independent setting. ^f4
- Extension beyond GGUF is partial: GPTQ achieves a code-security contrast "∆ = 53.4%" but content-injection contrasts are only "between 0.6% and 1.2%" (§6, p.8; Table 5 discussion). Original prose reports; this prevents treating every optimization-based quantizer as equally compromised by this recipe. ^f5

## Views

- The authors conclude that quantizer complexity alone does not establish security (Abstract; §7). Their mechanism uses approximate error-based weight intervals rather than needing exact rounding boundaries. No quantified confidence is given. ^v1
- They call finding noise levels without retrospective experimentation a "crucial future work avenue" (§6, p.9). The successful calibration is an experimental result, while a general deployment recipe remains proposed. ^v2

## Summary

This paper extends the earlier zero-shot attack to GGUF k-quants used in llama.cpp and Ollama. These quantizers jointly optimize groups of weights, defeating the earlier exact-boundary construction. The new attack estimates usable constraints from the error between full-precision and dequantized weights, then removes visible malicious behavior while preserving the quantized behavior sufficiently often.

A malicious contributor still needs to alter and finetune the full-precision release. The quantization software and the later distributor can remain honest. Thus a widely used format is the carrier and activation step; the paper does not demonstrate compromise of Ollama's registry, llama.cpp maintainers, or a cloud serving control plane. It tests three main model sizes, nine k-quant variants and three main attack scenarios, plus additional jailbreak experiments on aligned models.

The selected headline deltas in Facts establish large behavior changes, but are not evidence that all combinations reach those maxima. The authors also test attacking multiple k-quant types together. Their limited transfer experiment is informative: code-security contrast transfers better to HQQ/GPTQ than content injection. Later [[Widening the Gap - Exploiting LLM Quantization via Outlier Injection]] investigates broader quantizer coverage through another mechanism.

Gaussian noise can restore code security in the tested cases, but its useful magnitude differs by model. No signed-manifest, pinned-hash or production incident evaluation is reported. A comparison of full-precision and quantized outputs reveals the attack on the chosen probes; the paper supplies no assurance that routine utility tests or a finite generic probe suite detect an unknown objective.

## Key numbers

Nine k-quant variants, three main models; selected contrasts 88.7, 85.0 and 30.1 percentage points (Abstract; ^f2–^f3). Calibrated σ differs by a factor of ten between two tested models (§6; ^f4).

## Methods and limits

Known attack objectives, constrained finetuning, utility and attack-specific benchmarks; stable historical runtime reference b3612. The principal attack targets k-quants rather than the whole GGUF format family. No production compromise or measured ecosystem prevalence is documented. No replication was run here.
