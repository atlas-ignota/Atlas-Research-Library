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
title: "MELTing point: Mobile Evaluation of Language Transformers"
author: ["Laskaridis, Stefanos","Katevas, Kleomenis","Minto, Lorenzo","Haddadi, Hamed"]
issued: "2024-03-19"
publisher: "arXiv"
link: "http://arxiv.org/abs/2403.12844"
doi: "10.48550/arXiv.2403.12844"
arxiv: "2403.12844"
license: "arXiv.org perpetual non-exclusive license"
---

# MELTing point: Mobile Evaluation of Language Transformers

**Provenance.** Primary systems study found by following the sustained-inference paper's references. Read v4 (2024-07-25), experimental design, §§5–6 and Appendix A.1. Table 5 checked against structured HTML rows and quantization labels, not the flattened PDF alone. arXiv reports acceptance at MobiCom 2024; it is one work. An initial bib call returned HTTP 429; a later sequential retry verified the preprint bibliography and returned retracted: false. Supporting code: https://github.com/brave-experiments/MELT-public .

**Who is behind it.** Laskaridis, Katevas and Minto list Brave Software; Haddadi lists Brave and Imperial College London. Their expertise is mobile/edge systems, measurement and privacy. Brave has a product interest in private local AI, but this paper directly measures failures, energy and accuracy costs as well as feasibility.

## Facts

- Experimental grid pairs context "512, 1024, 2048" with generation lengths "64, 128, 256"; "all experiments were repeated three times" unless stated otherwise (§5.1 and footnote 7). As of v4, July 2024; original protocol. The grid's batch-size control is token batching, not a count of autonomous agents. ^f1
- iPhone 14 Pro, LLMFarm GPU: TinyLlama-1.1B q4_k throughput "24.6531±1.1295", Zephyr-3B q4_k "14.8165±0.4524", Llama2-7B q3_k "5.9889±0.1374" tokens/sec (Table 5). Same as-of; original measurements, checked against the HTML table's model/quantizer/device rows. These are generation rates during chat experiments. ^f2
- Samsung Galaxy S23, TinyLlama-1.1B 4-bit: "13.61±0.54 vs. 13.22±0.46 tok/sec on CPU and GPU, respectively" (§5.1 footnote 8). Same as-of; original comparison. A GPU path is not automatically faster than the phone's CPU. ^f3
- Their Mac Studio example runs Llama-2-7B, "4-bit quantized", at "46.8 tokens/sec" (§2.3). Same as-of; original contextual measurement; the text names M2-based Mac Studio but supplies less protocol detail for this example than for the phone study. ^f4
- In qualitative tests, some "≤3B parameters" models were "unusable with 3-bit precision", "mostly hallucinating or plainly repeating the prompt" (§5.4). Same as-of; original qualitative observation, not a universal quantitative threshold. ^f5

## Views

- Laskaridis and colleagues identify memory size/bandwidth, battery depletion and thermal interference with user experience as barriers to continuous local execution (§§5–6). They favor hardware/software co-design and possibly nearby edge offload; this is a systems recommendation based on the tested 2024 stacks, not a prediction that local agents remain impossible. ^v1

## Summary

MELT is an automated device farm and benchmark harness covering Android, iOS and Jetson systems. It distinguishes realistic chat experiments from controlled microbenchmarks and measures throughput, memory, energy and quality effects. The chat workload samples 50 multi-turn conversations from OpenAssistant, with a grid of context, generation and token-batch settings and normally three repeats.

The measured phone rates span useful but limited generation capacity. Appendix Table 5 gives roughly 25 tokens/s for a 1.1B q4_k model, 15 for a 3B q4_k model and 6 for a 7B q3_k model on an iPhone 14 Pro. The paper also records a Galaxy S23 case in which CPU inference slightly exceeds GPU inference. Smaller weight precision is not a free gain: some small 3-bit models produce unusable text, and 4-bit variants can be faster than 3-bit variants because packing and dequantization matter.

These data establish local generation and systems constraints, not agentic competence. The separate accuracy tests use knowledge/reasoning datasets and pretrained models, while the runtime tests use chat fine-tunes. Neither provides a task-completion horizon, autonomous resource acquisition or cyber success on the exact measured phone deployment. The later sustained-load paper expands the thermal measurement window but should not replace this broader multi-model baseline.

## Key numbers

- Table 5 iPhone 14 Pro: 1.1B q4_k 24.65, 3B q4_k 14.82, 7B q3_k 5.99 tokens/s (f2).
- §5.1: three repeats; context 512–2,048 tokens; output caps 64–256 (f1).
- No measured concurrent agent population; no paired quantized autonomy benchmark.

## Methods and limits

- Framework/device/version effects; comparisons concern 2024 stacks, not current hardware ceilings.
- Short-context conversational throughput and sustained thermal stress are different workloads. Accuracy and throughput often concern different model editions and measurement tasks.
- Many results are plotted; this note retains explicitly labeled table or prose measurements instead of estimating graph pixels.
