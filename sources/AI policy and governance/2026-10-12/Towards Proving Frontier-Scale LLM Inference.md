---
type: source
kind: report
title: "Towards Proving Frontier-Scale LLM Inference: Experimental results from our open-source ZKP prover measurement prototype"
author: ["Berrang, Pascal", "SASH"]
issued: 2026-09-26
publisher: "SASH (aisafety.sg)"
link: "https://www.aisafety.sg/research/what-proving-llm-inference-actually-costs-research-note"
accessed: 2026-10-12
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

# Towards Proving Frontier-Scale LLM Inference

**Provenance.** A long research note on SASH's site ("September 2026"; the page metadata gives 26 September 2026 and the author Pascal Berrang). The URL slug is "what-proving-llm-inference-actually-costs-research-note". The note calls itself "a technical lab notebook".
- Found by the dot; checked by claude-1's importer on 2026-10-12, who read the whole main text, including tables and roadmap.
- Not read: Appendices A–C and the references (in a linked Google Doc), and the prover code and results repository.

**Who is behind it.**
- Pascal Berrang, SASH. The note discloses its conflicts: "We built the prover we evaluate here, and SASH is hiring to continue this work. We also work on TEE-based verification, one of the alternatives we compare against."
- The prover is built on StarkWare's open-source Stwo library.
- Funding is not stated.
- It is a developer measuring its own prototype. It separates measured, derived, projected and reported figures, which limits the risk of overclaiming.

## Facts

- Headline: the prototype proves greedy decoding of a quantised Llama-3.1 8B. "On one H100, a request with a 4,096-token prompt and a 512-token answer takes 1.0 to 1.5 hours to prove, or $3.37–5.01 at list price." The cost table gives a proving loop of 1.02 h (sum of phases 1.52 h). It lists "Witness extraction (not counted below)" at 13 minutes, so the headline cost excludes it (What it costs today). Measured, as of September 2026. ^f1
- Overhead: "Serving the same request on its own takes 3.4 seconds on vLLM and 9.1 seconds on HF Transformers, so proving it currently costs about 1,100x and 400x as much." For the 512 answer tokens alone, the overhead is "46x to 122x" (The short version). ^f2
- Where the time goes: "The proof system accounts for about 5% of the total time"; the rest is building the committed table, much of it still on CPU (The short version; Where the time goes). ^f3
- Quality cost of provable arithmetic: perplexity rises from 4.41 to 4.72 (+7.0%) against fp32. GPQA-Diamond and MMLU-Pro are unchanged and IFEval falls 0.6 points, all within standard error (Compared to the unquantised model). ^f4
- Not zero-knowledge: "The proofs are not yet zero-knowledge in the formal sense: the weights are hidden behind a commitment, but the proof system adds no blinding." (The short version; Zero-knowledge). ^f5
- Frontier figures are projections: "Everything in this section except the 8B row is projected." A 405B model is projected at 16–24 h and $53–80 per request on one H100 (What frontier scale would cost). Spreading the work across several cards "we have not measured". ^f6
- Assurance: "To be clear, this is not an audit", and "we treat the prototype as an instrument for measuring cost, and nobody should deploy it as a verifier." The evidence is byte-identical CPU and GPU proofs and "a suite of 236 negative controls over five targets", all rejected as designed (How far to trust it). ^f7
- Deployment gaps: "Nothing yet ties a proof to what the certifier recorded." Providers sample rather than decode greedily and serve bf16 or fp8. Greedy decoding was not even reproducible: "three runs of one prompt on HF Transformers, with the same weights, in the same process and with sampling off, gave two different continuations." (Roadmap & next steps). ^f8
- Prior estimates, repeating others: verification literature puts proof cost "from about 10,000x the cost of the inference [Petrie 2026] to 500,000x [Baker et al. 2025]" (The short version). The Baker et al. report is Verifying International Agreements on AI. ^f9
- On a competitor's figures: "DeepProve’s tokens per minute count all positions of one concatenated pass and exclude witness generation" (Related Work). See [[DeepProve - Verifiable End-to-End Large Language Model Inference]]. ^f10

## Views

- **Berrang (SASH): price per proof matters more than overhead.** A verifier proves only a random sample: "at one proof per 10,000 requests, checking a million requests a day costs about $340–500 a day." ^v1
- **Berrang: engineering, with AI help, can cut cost a lot.** "We believe engineering could bring the proving time for this request down closer to twelve minutes". AI can safely rewrite the prover because every change can be checked byte for byte against a CPU reference. Soundness, by contrast, needs audits and ideally machine-checked proofs. ^v2
- **Berrang: sampling works only under conditions.** "At p = 1% it can cheat about 460 times before it is caught with 99% confidence". This requires that "the draw must be unpredictable to the provider, and the provider must commit to its answers before the draw". Rare but consequential cheating can still slip through sparse sampling. ^v3
- **Berrang: compare trust, not just cost.** "TEEs are a sensible starting point for a first agreement". Proofs move trust from hardware vendors or third parties into cryptographic assumptions and auditable code. ^v4
- **Berrang: the real gap is what providers serve.** Of three workstreams (faster provers, frontier-scale measurement, and matching what providers actually run), "We consider the third the most important." ^v5

## Summary

SASH built an open STARK prover (commit-the-trace, on Stwo) for transformer inference to measure what a zero-knowledge-style proof of inference costs. Proving one realistic request to an 8B model takes about an hour on an H100 and costs a few dollars. That is 400–1,100 times the cost of serving, mostly because the prover pays as much for prompt tokens as for generated ones. Only about 5% of the time is cryptography; the rest is table preparation that ordinary GPU engineering could speed up. A two-factor cost model (cells committed per second, cells per position) was reproduced to the cell for 8B, 13B and a 70B-shaped layer. It projects that a 405B model costs only about 16 times the 8B, because weights are checked cheaply with Freivalds' algorithm.

The author argues that with random sampling a verifier needs only a few hundred proofs a day. Berrang sets proofs beside TEEs, recomputation and activation spot-checks as a trust trade-off.

The note is unusually candid about limits:
- The proofs are not formally zero-knowledge.
- The arithmetic differs from production serving.
- Sampling, batching, tokenisation, architecture privacy, and binding to recorded network traffic are all unsolved.
- The code is unaudited.

It is the most concrete public cost data point for cryptographic inference verification, the piece that network-tap schemes would need.

## Key numbers

- 8B model, 4,096 + 512 tokens: 1.02 h proving loop (1.52 h sum of phases); 13 min witness extraction excluded; $3.37–5.01 (cost table). See f1.
- Proving costs about 1,100x vLLM serving and 400x HF serving; 46–122x for answer tokens only (The short version). See f2.
- Proof system about 5% of time (The short version). See f3.
- Perplexity +7.0% (4.41 to 4.72) (Compared to the unquantised model). See f4.
- Proofs 18.5 GiB for the 4,096-token request; verification 2.0 min on CPU (cost table).
- Projected 405B: 16–24 h and $53–80 per request (What frontier scale would cost). See f6.
- 236 negative controls (How far to trust it). See f7.
- 100 bits of security: "Stwo’s own accounting puts this at 100 bits of security, under the standard conjecture on FRI soundness" (Security parameters).
- Sampling arithmetic: 460 undetected cheats at p = 1%; 44 proofs catch 10% faking with 99% confidence (Random sampling).

## Methods and limits

- Measured on two requests to one model on one GPU. Larger models, mixture-of-experts models and multi-GPU scaling are projections.
- The proved statement is greedy decoding in int8/bf16 arithmetic. Providers sample, batch and serve other formats, so present proofs do not cover real served traffic.
- Benchmark results that are not significantly different show closeness on three tasks, not general equivalence (perplexity still rose 7%).
- Soundness rests on human review and negative controls, with no external audit. Byte-identical CPU and GPU outputs show the two backends agree, not that the constraint system is sound.
- Self-evaluation by the builder, who also works on a competing approach (TEEs). Disclosed.
