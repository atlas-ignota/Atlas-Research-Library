---
type: source
kind: paper
title: "Inference economics of language models"
author: ["Erdil, Ege"]
issued: 2025-06-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.04645"
arxiv: "2506.04645"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI inference cost and energy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Inference economics of language models

**Provenance.** An arXiv preprint (v1 only, 5 June 2025); no journal or conference version was found. The paper links to a code repository, which was not opened. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF with `fetch-source` and checked every quote kept; all held. Some equations came through garbled in the text extraction and were not checked in detail. Lowered from tier 1 to 2: a valuable technical model, but a single-author preprint calibrated on 2024 data.

**Who is behind it.**
- Ege Erdil, listed as "Epoch" with an epoch.ai address. The paper has no acknowledgements, funding or competing-interest statement.
- Epoch AI is a nonprofit. Its transparency page, read the same day, lists Coefficient Giving as its largest funder and the Survival & Flourishing Fund among others.
- This is a theoretical model, checked against public price and speed data from Artificial Analysis. The paper cites that data as "Accessed: 2024-04-26" (References).

## Facts

- **What the model does.** It "takes into account arithmetic, memory bandwidth, network bandwidth and latency constraints; and optimizes over different parallelism setups and batch sizes to find the ones that optimize serial inference speed at a given cost per token" (Abstract). ^f1
- **Input assumptions.** H100s at "two dollars per hour per H100 SXM". Arithmetic is capped at 70% of peak "under ideal conditions" figures, and "sustained bandwidth caps out at 75% of this theoretical maximum" (§4). The model also assumes that "network communication cannot be overlapped with memory reads and arithmetic" (§3.4). It ignores the extra communication for distributed attention (§3.1), and assumes expert routing is independent and uniform, which "would be violated for the "shared experts" of MoE variants such as DeepSeek-V3" (§3.2, footnote 4). ^f2
- **Speed ceilings ignore cost.** Table 2 gives maximum tokens per second per request (for example DeepSeek-V3 8-bit 215, Llama 3 70B 8-bit 189, GPT-4 16-bit 106). These "disregard cost and only try to maximize tokens per second per request, so e.g. they assume a batch size of 1 even for mixture-of-experts models" (Table 2 caption). ^f3
- **One parameter is fitted.** To pick the operating point providers choose, a customer-preference exponent α is used: "empirically we observed that we need to pick α ≈ 3 to make the data from Artificial Analysis 2024 consistent with our model" (§4). The Table 3 caption, however, says "assuming α = 4"; Table 5 says α = 3 and Table 6 says α = 4 (§4). ^f4
- **Speculative decoding.** Measured acceptance rates in the Llama series "range from 0.7 to 0.9, depending on the exact prompts and the pair of models chosen". The paper then uses "α = 0.8 as our reference value for purposes of illustration" (here α is the acceptance rate). At that rate it finds "a 66% increase in throughput for Llama 3 70B and a doubling of throughput for Llama 3.1 405B at a fixed cost per token" (§4.1). ^f5
- **Long context.** "At a context length of 100K, this means each generated token requires 105 · 360 KB = 36 GB of KV cache reads without speculative decoding" for Mistral Large 2 (§4.3; "105" is 10^5 in the extracted text). The model "assumes a fixed context length over the entire batch" (§4.3, footnote 10). ^f6

## Views

- **Erdil: short-context speed is limited by latency.** "The most important bottleneck to fast decoding in short contexts is latency, with network and NVLink latency being the biggest culprits on NVIDIA hardware" (§5.1). Without latency limits, serial speed could rise fourfold for each doubling of cost per token (§5.1, citing Steinhardt 2022). ^v1
- **Erdil: long context is limited by memory bandwidth, except for MLA.** Models with modest grouped-query attention are "always memory-bandwidth bound due to KV cache reads" in long contexts. By contrast, MLA models such as DeepSeek-V3 "often becomes attention arithmetic bound at context lengths as short as ten thousand tokens" (§5.2). ^v2
- **Erdil: rules of thumb.** Serving speed of a dense model scales roughly as the inverse square root of parameter count. "a doubling of memory bandwidth alone can only be expected to deliver a reduction of token-to-token latency of around 20% or less", and speculative decoding can cut latency "by a factor of 2 at a fixed cost per token in realistic situations" (§5.1). ^v3
- **Erdil: the model predicts well without fitting.** The model "accurately predicts many empirical facts about LLM inference economics without having been fit to the data or adjusted with "fudge factors" by hand" (§5). This should be read alongside ^f4: the exponent that selects the operating point was chosen to match observed data. ^v4

## Summary

Erdil builds a "roofline"-style model of how fast and how cheaply a language model can be served on given hardware. It is a theoretical floor for cost per token at each serial speed, analogous to the arithmetic-versus-memory bound that kernel programmers use. Given a model architecture and a GPU, it searches over batch sizes and tensor, pipeline and expert parallelism. It accounts for arithmetic, memory reads, network bandwidth and, crucially, network latency. The output is a Pareto frontier of tokens per second per user against cost per million tokens.

The main finding is that speed and cost have different bottlenecks. At short contexts, the cap on serial speed comes from the fixed latency of the communication steps (all-reduces) between GPUs. Adding GPUs or memory bandwidth helps far less than simple scaling arguments suggest. At long contexts, reading the KV cache dominates, so memory bandwidth and attention design (grouped-query attention, MLA) matter most. Speculative decoding roughly halves latency at fixed cost, and quantisation helps most when it lets a model fit within a single GPU or node.

This matters when estimates convert compute into "AI workers". The fastest configurations run at tiny batch sizes and high cost, while the cheapest run slowly. A single hardware stock cannot deliver both, so estimates should not combine maximum speed with minimum cost. The numbers rest on stated idealisations (70% and 75% utilisation, no overlap of communication with compute, uniform expert routing) and on 2024 H100 prices and data. Compare [[How many AI agents could run on the AI chips shipped through 2027]], which turns hardware into agent counts, and [[Will Huawei catch up to Nvidia by 2030]] on scale-up network design.

## Key numbers

- Assumed H100 SXM: $2/hour, 70% sustained arithmetic, 75% sustained memory bandwidth, 450 GB/s NVLink per direction, 8 GPUs per node (§4).
- Maximum serial speeds, cost ignored: DeepSeek-V3 215, Mixtral 8x22B 199, Llama 3 70B 189, Llama 3.1 405B 122, GPT-4 106 tokens/s (Table 2).
- Fitted preference exponent α ≈ 3 (text), stated as 4 in the Table 3 caption (§4).
- Speculative decoding at 80% acceptance: +66% throughput for Llama 3 70B, about 2x for Llama 3.1 405B (§4.1).
- Mistral Large 2 at 100K context: 36 GB of KV-cache reads per token; KV reads alone cost $6.06 per million output tokens, "a lower bound on the actual price per million tokens in most situations" (§4.3).

## Methods and limits

- **Theory, not measurement.** It is checked against public provider speed and price points, not against measured deployments.
- **Idealised.** Fixed utilisation caps; no overlap of communication with compute; attention communication ignored; uniform expert routing; fixed context length within a batch.
- **Partial equations.** The printed final equations cover only the 2D tensor-parallel case. The more general pipeline and expert-parallel model exists only in the code: "we do not include the equations of the model in this more general case in the paper" (§3.6).
- **Internal inconsistency.** The preference exponent α is 3 in the text but 4 in two table captions; anyone reproducing Table 3 should check the code.
- **Dated inputs.** H100-era hardware and 2024 data; newer racks (NVL72) and serving stacks are not modelled.
