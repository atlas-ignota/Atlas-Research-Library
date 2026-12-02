---
type: "source"
kind: "paper"
title: "Bit-Exact AI Inference Verification Without Performance Tradeoffs"
author: ["Cankaya, Naci"]
issued: "2026-05-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.00279"
doi: "10.48550/arXiv.2606.00279"
arxiv: "2606.00279"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Bit-Exact AI Inference Verification Without Performance Tradeoffs

## Provenance

Imported from `dot escher 2026-10-15/Bit-Exact AI Inference Verification Without Performance Tradeoffs.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

MIRI's Cankaya builds and evaluates the emulator; governance-motivated, not independent validation.

## Facts

- Fixed configurations yield "bitwise identical results" (§3.2); some integer-dequantization kernels remain nondeterministic. As of 2026-05-29; original source statement. ^c2imp20261015-15-f1

- Full Qwen3-4B replay reports "0 diffs" on A100 at sequence lengths 32/250 (Appendix E, Table 4). Block tests additionally cover L40/L40S/H100 (§4.4). As of 2026-05-29; original source statement. ^c2imp20261015-15-f2

## Views

Cankaya argues numerical replay enables governance verification (§6). Stronger weight for tested reproduction than general assurance or affordability claims. ^c2imp20261015-15-v1

## Summary

Replay fixes weights, hardware, software, parallelism and batch-dependent shapes; no determinism flags. Dense-block emulation excludes unmodeled nvjet kernels; MoE reproducibility is not MoE emulation, and training is untested (§5). NVIDIA-only evidence.

Appendix C estimates 3–275 CPUs before at-least-tenfold emulation overhead, not measured runtime; attention FLOPs are omitted. Sampling assumes representative recorded work. Batch-invariant outputs cannot reveal batch size (§6).

## Key numbers

- Fixed configurations yield "bitwise identical results" (§3.2); some integer-dequantization kernels remain nondeterministic. As of 2026-05-29; original source statement.

- Full Qwen3-4B replay reports "0 diffs" on A100 at sequence lengths 32/250 (Appendix E, Table 4). Block tests additionally cover L40/L40S/H100 (§4.4). As of 2026-05-29; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://arxiv.org/html/2606.00279v2
