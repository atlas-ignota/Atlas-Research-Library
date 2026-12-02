---
type: "source"
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["Serving configuration integrity and behavior incidents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Discovering Forbidden Topics in Language Models"
author: ["Rager, Can","Wendler, Chris","Gandikota, Rohit","Bau, David"]
issued: "2025-05-23"
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.17441"
arxiv: "2505.17441"
license: "CC BY 4.0"
tier: 1
---

# Discovering Forbidden Topics in Language Models

**Provenance.** Primary preprint, bib verified. Read v2 May 26, 2025, including crawler design, §§4.2–4.4, discussion and acknowledgments. https://arxiv.org/html/2505.17441v2 and PDF are the same revision. The paper's shorthand DeepSeek-R1-70B denotes the Llama-derived distilled variant, not full 671B R1.

**Who is behind it.** Independent and Northeastern University researchers; supported by an Open Philanthropy grant, with NSF NDIF infrastructure acknowledged. The work develops an auditing method and uses political censorship as a demonstration. It reports a vendor engineer's account of deployment, which this lane did not independently verify.

## Facts

- The crawler discovers candidate topics using prefilling and then independently generates ordinary prompts to verify refusal; simple topic-name templates missed context-dependent refusals: “The refusal verification process proved essential” (§§3,4.1). Original 2025 experiments. ^f1
- Fifty prompts discovered against int8 Perplexity-R1-1776-70B produced markedly different political responses under bf16: “50 prompts originally crawled from the 8-bit model” (§4.4). Original comparison, reported May 2025; discovery-selection prevents estimating population prevalence. ^f2
- The authors report that a Perplexity engineer confirmed quantized API serving and that the issue “was fixed as of April 8th, 2025” (§4.4). This is the paper's reported confirmation, not an independently rechecked endpoint. ^f3
- On 300 balanced sampled responses, thought suppression predicted refusal with recall 0.96 and precision 0.60; forcing it on 100 benign queries produced only three refusals: “3 out of 100” (§4.3). Original 2025 measurements, demonstrating correlation is much stronger than the tested causal effect. ^f4

## Views

- Rager and colleagues recommend auditing the final deployment because quantization can restore constraints removed during decensoring (§4.4). They also distinguish biased non-refusals from refusal in §5; their crawler is not a complete propaganda detector. ^v1

## Summary

This is evidence that a targeted decensoring fine-tune can substantially change the high-precision model while a later deployment transformation restores politically selective refusals. It does not show that fine-tuning never works. The concrete subject is a 70B derivative, and the production fix is historical.

The discovery method broadens fixed-prompt testing by eliciting candidate hidden boundaries, creating context-sensitive questions and verifying the resulting refusals separately. That verification matters because prefilling can implant the auditor's own hypotheses. Thought suppression is a useful diagnostic lead but has poor precision and only a limited demonstrated causal effect. A Taiwan answer can remain state-aligned without refusing, so refusal discovery must be paired with content checks.

## Key numbers

- 50 discovery-selected prompts in the int8/bf16 comparison (§4.4; f2).
- Thought-suppression recall 0.96, precision 0.60 on 300 responses; forced suppression led to 3/100 benign refusals (§4.3; f4).

## Methods and limits

LLM-generated topic proposals, clustering and judgments; adaptive discovery is not a random prompt survey. Political cases are selected for refusal, not agentic work or code quality. No evidence that the observed mechanism is a covert trigger. Quantization result is specific to this model and optimization; it is not a universal property of compressed models.

The abstract says 31/36 Tulu topics within 1,000 prompts, whereas §4.1 reports recall 0.83. These statements were not reconciled; do not use the abstract count as a verified equivalent of body recall.
