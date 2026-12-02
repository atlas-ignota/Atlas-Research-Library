---
type: source
kind: paper
title: "ProofWright: Towards Agentic Formal Verification of CUDA"
author: ["Chatterjee, Bodhisatwa","Zagieboylo, Drew","Damani, Sana","Hari, Siva","Kozyrakis, Christos"]
issued: 2025-11-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.12294"
arxiv: "2511.12294"
license: "CC BY 4.0"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure","AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ProofWright: Towards Agentic Formal Verification of CUDA

**Provenance.** Primary preprint, found through generated-GPU-code proof searches; read [v2, March 18, 2026](https://arxiv.org/html/2511.12294v2), §§6–7 and data availability. v1 appeared November 15, 2025. Bibliography verified by arXiv helper; placeholder journal/DOI strings in HTML are not bibliographic evidence.

**Who is behind it.** Georgia Tech, NVIDIA Research and Stanford authors evaluating their own approach. Vendor affiliation matters for positive GPU tooling claims. No production verification deployment established.

## Facts

- Of 100 generated KernelBench Level 1 programs, 74 received memory/thread-safety proofs and 14 full functional-equivalence results; three more were partial (§§6.1,6.5). For successful equivalence cases, "These lowered annotations were manually validated to match the Rocq specification." (§6.5). As of March 2026; original experiment. ^f1
- The verifier "does not yet model several modern CUDA features" (§7), including tensor-core instructions. As of v2; original limitation. ^f2

## Views

- Chatterjee and colleagues propose feedback-driven agent generation of proof annotations to overcome GPU-code validation bottlenecks; their support is bounded benchmark coverage rather than isolation proof. ^v1

## Summary

ProofWright combines Rocq specifications and LLM-generated annotations with VerCors checks for generated CUDA code. Memory/thread safety and functional equivalence are separately assessed. Lowering annotations remains a trusted gap, with manual validation in the successful functional cases. The reported outcomes do not verify all generated kernels or all CUDA features.

Library inference: this is an important adjacent capability for accepting agent-written arithmetic kernels, especially when memory bugs could disrupt a training or inference process. The proof target is still the program’s behavior within the modeled execution environment. It does not show that the driver enforces process ownership, that DMA mappings are confined, or that GPU firmware cannot read protected model weights.

A verification agenda should therefore keep two deliverables separate. One is a correct and race-free computation under explicit preconditions. The other is an isolation boundary that protects against arbitrary malicious computations. The second must survive even when the first is absent. Treating successful application-kernel verification as evidence of verified GPU containment would skip precisely the lower layers Redwood’s infrastructure question points toward.

## Key numbers

§§6.1/6.5: 74/100 memory/thread-safe; 14 full and three partial functional-equivalence results (f1). These denominators must not be combined.

## Methods and limits

Claude-generated benchmark kernels and annotation/prover loop. Trusted lowering/manual correspondence checks; unsupported modern CUDA features. No driver, IOMMU, firmware or interconnect proof.
