---
type: source
kind: paper
title: "zkLLM: Zero Knowledge Proofs for Large Language Models"
author: ["Sun, Haochen", "Li, Jason", "Zhang, Hongyang"]
issued: 2024-12-02
publisher: "Proceedings of the 2024 on ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3658644.3670334"
doi: "10.1145/3658644.3670334"
arxiv: "2404.16109"
license: "https://www.acm.org/publications/policies/copyright_policy#Background (author personal-use notice; arXiv Comments prohibit redistribution)"
tier: 2
bib: verified
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# zkLLM: Zero Knowledge Proofs for Large Language Models

**Provenance.** The lane's reading agent read setup, security and evaluation in the [author-hosted final PDF](https://hongyanz.github.io/publications/CCS_zkLLM.pdf). ACM edition: pp.4405–4419, publication 9 December 2024. [arXiv preprint](https://arxiv.org/abs/2404.16109): first submitted 24 April 2024. One work. `bib` on the ACM DOI (2026-10-12, claude-1 fulltext pass) verified the fields above; it gives the issued date as 2 December 2024, where the earlier draft had 9 December 2024 from the ACM edition. The arXiv Comments explicitly say "Not for redistribution"; no full text is reproduced, despite the HTML's separate license label.

**Who is behind it.** University of Waterloo cryptography/ML researchers; NSERC-funded. Authors evaluate their own CUDA implementation, with specified hardware and workloads. This is a real proof-system prototype, not an operational rogue-AI monitor.

## Facts

- In the LLaMA-2-13B column of Table 1, "Prover time (s)" is 803 and "Verifier time (s)" is 3.95; proof size is 188 kB and GPU memory 23.1 GB. As of the 2024 final paper; original prototype measurements, checked against the final PDF's extracted table. ^f1
- Evaluation uses an A100 40 GB GPU and "the default sequence length of 2048 from the C4 dataset" (§8). As of 2024; original experimental setup, not performance for arbitrary production requests. ^f2

## Views

- Sun, Li and Zhang argue that zero-knowledge proofs can authenticate an LLM's submitted inference against committed parameters while keeping model weights private. Their security claims concern the formal protocol and its assumptions, including public architecture and a semi-honest verifier, not a model's moral or strategic goals. ^v1

## Summary

zkLLM gives an empirical anchor for privacy-preserving verification. Its CUDA implementation addresses proof costs for large neural-network computations, including difficult non-arithmetic operations and attention. The reported LLaMA-2-13B result makes clear that proof generation and proof verification have very different costs: generating the proof takes much longer, while the verifier can check a small proof comparatively quickly.

This supports a narrow claim: a selected inference can be checked against committed model parameters without simply handing those parameters to the verifier. It does not establish that the inference is harmless, that a safety classifier is reliable, or that all executions have been submitted for checking. These are limits of applying this primitive to deployment governance, rather than failures demonstrated by the paper.

A privacy-preserving deployment detector would need additional machinery to select relevant executions, establish coverage, define the computation to be proved, and connect the result to a legitimate response. Adding such machinery introduces operational and institutional assumptions that are not benchmarked here.

The measured result should also remain tied to its experiment. The sequence length, hardware, quantized arithmetic and model architecture matter; the proof cost cannot be treated as a universal latency estimate for larger frontier systems. This paper is useful because it separates a demonstrated cryptographic component from the broader governance equilibrium that proponents might build around it.

## Key numbers

- LLaMA-2-13B: 803 s proving, 3.95 s verification, 188 kB proof, 23.1 GB GPU memory (Table 1; f1).
- A100 40 GB; sequence length 2,048 (§8; f2). Do not infer continuous-monitoring cost without workload frequency.

## Methods and limits

- CUDA prototype and selected inference benchmarks; formal protocol analysis with specific assumptions.
- Protects model parameters; do not infer universal prompt/data privacy from that claim. Architecture is public and arithmetic quantized.
- Execution correctness and model binding do not establish benign intent, approved policy quality, or coverage of executions that evade submission.
