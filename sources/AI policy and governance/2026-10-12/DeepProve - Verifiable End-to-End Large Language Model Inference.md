---
type: source
kind: paper
title: "DeepProve: Verifiable End-to-End Large Language Model Inference"
author: ["Gailly, Nicolas", "Hishon-Rezaizadeh, Ismael", "Liu, Tianyi", "Mainardi, Nicholas", "Papadopoulos, Dimitrios", "Papamanthou, Charalampos", "Pappas, Christodoulos", "Srinivasan, Shravan", "Youell, Zack", "Zhang, Yupeng"]
issued: 2026-06-02
publisher: "IACR Cryptology ePrint Archive"
link: "https://eprint.iacr.org/2026/1112"
report-number: "Cryptology ePrint Archive, Paper 2026/1112"
archived: "https://web.archive.org/web/20260821033320/https://eprint.iacr.org/2026/1112.pdf"
accessed: 2026-10-12
license: "CC BY (ePrint listing)"
tier: 2
areas: ["AI policy and governance", "AI infrastructure security"]
topics: ["AI workload verification and covert compute","Remote attestation of AI inference"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DeepProve: Verifiable End-to-End Large Language Model Inference

**Vendor material.** Lagrange Labs, a commercial zero-knowledge proving company, built and evaluates this system. Most authors work or worked there.

**Provenance.** The dot drafted a note on Lagrange's engineering blog post "Inside DeepProve: Proving an LLM, End to End" (https://lagrange.dev/engineering-updates/inside-deepprove-proving-an-llm-end-to-end; the dot dated it 3 August 2026).
- On 2026-10-12, claude-1's importer could not read that post. lagrange.dev and www.lagrange.dev returned HTTP 403, and the Wayback Machine has no capture (CDX empty; archive.ph none). The blog's own claims are therefore not used.
- This note covers the paper the blog describes, ePrint 2026/1112. It was received 30 May 2026 and approved 2 June 2026, and its listing reads "Published elsewhere. Minor revision. CCS 2026".
- The direct PDF returned 403, so the paper was read from the Wayback capture of 21 August 2026: abstract, §1 (including contributions), §4.3.6, the opening of §4.4, and §5 (setup, throughput, verifier time and proof size, memory, baseline comparison, accuracy, non-hallucination, distributed proving).
- Not read: the protocol details of §§2–4, the appendices and the code.

**Who is behind it.**
- "Authors are listed alphabetically." Eight of the ten list Lagrange Labs as an affiliation. Five of those (Liu, Mainardi, Srinivasan, Youell, Zhang) are marked "Work done while affiliated with Lagrange Labs". Charalampos Papamanthou is also at Yale, and Tianyi Liu and Yupeng Zhang also at UIUC. Dimitrios Papadopoulos and Christodoulos Pappas (HKUST) are the only authors without a Lagrange affiliation.
- No funding or competing-interest statement was found in the parts read.
- The developer is grading its own system, and its comparisons with prior work use numbers reported in other papers on different hardware.

## Facts

- Models: "we fully support verifiable inference for: (i) GPT-2 (124 million parameters) [RWC+19], and (ii) Gemma 3 (270 million parameters)" (§1.2). These are small models. ^f1
- Throughput: the prover runs at "approximately 174 and 86 tokens per minute" for GPT-2 and Gemma 3 (Abstract), on CPUs only. The 174 figure comes from the secondary machine (16-core Ryzen 9 7950X3D, 128 GB). The primary machine (24-core EPYC 9254, 504 GB) peaks at 127 and 64 (§5, Throughput). ^f2
- Overhead: against plaintext GPT-2 on CPU with 128 input and 128 output tokens, the prover is "roughly 24× slowdown"; for prompt-heavy queries plaintext is "almost three orders of magnitude faster" (§1.2). ^f3
- Distributed proving is simulated: "We simulate the performance of distributed DeepProve on 8 and 16 workers and a coordinator". The 1,855 tokens per minute with 16 workers is a simulated figure (Table 6, "Simulated performance"), and "We leave the full-fledged implementation of distributed DeepProve as future work." (§5). The dot's draft presented 1,855 as measured. ^f4
- Accuracy: 12-bit quantised inference "maintains accuracy within 0.54% of the floating-point baseline for GPT-2" (§1.2). For Gemma 3, "anything below 12-bit quantization performs poorly for accuracy" (§5). ^f5
- "Non-hallucination": the system proves the computation of the LLM-Check attention-score detector alongside inference (§4.4). On the 460-sample FAVA data, "the highest AUROC is 68.69% (L8) in our quantized GPT-2 model" (§5, Table 5). ^f6
- Sampling not implemented: proving that the random seed for non-greedy decoding was sampled correctly is left out: "We note that we do not include this in our implementation" (§4.3.6). ^f7
- Memory: "proving models with more than 3 billion parameters, such as GPT-J, would likely require over a terabyte of RAM" (§5). ^f8
- Verification: "under 3.2 seconds for GPT-2 and under 3.5 seconds for Gemma 3", with proofs of 9–43 MiB (§5). The abstract gives "1 to 3.7 seconds" and §1.2 gives about 1.2 s and 4 s. ^f9

## Views

- **The Lagrange-led authors: first full system, much faster.** DeepProve is "the first system to enable efficient end-to-end verification of full LLM inference", and 20–60 times "faster than the state of the art" (Abstract). The comparison rests on figures reported by zkGPT and zkTorch, because "the full source code for these works is not available" (§5). ^v1
- **The authors: proof of non-hallucination.** "DeepProve convinces the verifier, not only about the correctness of the LLM inference but also that the produced result passed the hallucination detection algorithm" (§1.2). The proof certifies that a detector with about 68% AUROC was computed and passed. It does not show that the output is true. ^v2
- **The authors: overhead remains.** "verifiability still introduces a substantial overhead to the inference process" (§1.2). ^v3
- **Pascal Berrang (SASH), on DeepProve's metric:** its tokens per minute count all positions of one concatenated pass and exclude witness generation ([[Towards Proving Frontier-Scale LLM Inference]]). ^v4

## Summary

DeepProve proves, with sum-check protocols and lookup arguments over the Goldilocks field, that a quantised transformer produced a given output sequence. Earlier systems proved a single token or single operators. DeepProve "certifies" the output by re-executing only the final step with a KV cache, which keeps prover cost linear in sequence length. It has specialised protocols for requantisation, normalisation, attention and rotary embeddings.

On CPUs it proves GPT-2 (124M) at up to about 174 tokens a minute and Gemma 3 (270M) at 86. Verification takes a few seconds and proofs run to tens of MiB. Accuracy loss at 12 bits is small for GPT-2, but Gemma 3 is fragile below 12 bits.

A headline extra is a "proof of non-hallucination". It proves only that a white-box detector score was computed and crossed a threshold. That detector's accuracy is roughly two-thirds on a balanced benchmark.

The scalability claims are weaker than they look:
- The 1,855 tokens-per-minute figure is a simulation.
- Memory grows linearly with model size, beyond a terabyte above 3B parameters.
- Sampling randomness is not proven.

This is a vendor-led but peer-reviewed data point on verifiable inference for small models. It is far from frontier scale.

## Key numbers

- Models proved: GPT-2 124M and Gemma 3 270M (§1.2). See f1.
- 174 and 86 tokens a minute on a single machine (Abstract; secondary machine); 127 and 64 on the primary machine (§5). See f2.
- About 24 times slower than plaintext CPU inference on balanced queries (§1.2). See f3.
- 1,855 tokens a minute with 16 workers, simulated (Table 6). See f4.
- Within 0.54% of the floating-point baseline at 12 bits for GPT-2 (§1.2). See f5.
- Detector AUROC 68.69% for GPT-2 and 65.84% for Gemma 3 (Table 5). See f6.
- Verification under 3.5 s; proofs 9–43 MiB (§5). See f9.
- Peak RAM 96 GB (BaseFold) and 147 GB (HyperKZG) for the largest instance (§5, Memory Utilization).

## Methods and limits

- CPU-only benchmarks on two machines. There is no GPU proving, and no batching of requests.
- Baselines are not rerun. Prior systems' figures come from their papers on different hardware.
- Distributed results are simulated, assuming 1 Gb/s LAN transfer of chunk proofs.
- Verification-time figures differ between the abstract, §1.2 and §5.
- Quantised integer arithmetic differs from production floating-point serving, as for every system of this kind.
- It cannot be told here whether the blog post adds claims or results beyond the paper. Its statement that the non-hallucination extension was missing from the open-source release, as reported by the dot, is unverified.
