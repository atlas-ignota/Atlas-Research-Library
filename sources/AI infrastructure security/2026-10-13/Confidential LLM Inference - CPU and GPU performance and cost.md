---
type: "source"
kind: "paper"
title: "Confidential LLM Inference: Performance and Cost Across CPU and GPU TEEs"
author: ["Chrapek, Marcin","Copik, Marcin","Mettaz, Etienne","Hoefler, Torsten"]
issued: "2025-09-23"
publisher: "arXiv"
link: "https://arxiv.org/abs/2509.18886"
arxiv: "2509.18886"
license: "CC BY 4.0"
tier: 1
bib: "page"
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference", "AI inference cost and energy"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Confidential LLM Inference: Performance and Cost Across CPU and GPU TEEs

**Provenance.** Version 1 HTML and the authors' [15-page PDF](https://spcl.inf.ethz.ch/Publications/.pdf/chrapek-confidential.pdf) read for architecture, experimental setup, GPU results, cost comparisons and acknowledgements. Bib helper returned HTTP 429; metadata taken from the paper, retraction check pending. Full text wanted.

**Who is behind it.** ETH Zurich systems researchers; funded by ETH-Domain UrbanTwin with additional Intel support and hardware resources. Hardware-vendor support may affect platform emphasis, though this is an academic measurement study.

## Facts

- H100 GPU throughput penalties are "4–8%" (Abstract; §V-C, p.8). As of 2025-09-23; original inference measurements, not per-receipt attestation timing. ^f1
- Small-model cost comparisons use "spot prices offered by Google Cloud Platform" in US East 1, fixed 128 GB CPU memory and varying core count (§V-D2, p.9). Same date; original price-based calculation, not a current cloud quotation. ^f2
- Confidential H100 can be "up to 100% more expensive" than CPU TDX for low-compute Llama2-7B cases; the advantage disappears at batch 128 (§V-D2, p.9). Same date; original comparison, not the premium over a nonconfidential GPU. ^f3
- Full RAG workloads show "6-7% degradation" under TDX (§VI, p.10). Same date; original measurements of protected retrieval pipelines. ^f4

## Views

- Chrapek and colleagues recommend CPU TEEs for relatively small, unsaturated workloads and GPU TEEs as compute intensity rises (§V-D, Insight 11). Confidence is qualitative, tied to measured configurations. ^v1

## Summary

The paper evaluates complete LLM inference within Intel SGX/TDX and NVIDIA H100 confidential environments. Its cost contribution is broader than an isolated attestation call: it considers protected serving, application compatibility and which hardware is economical for a workload. CPU tests use Llama2 7B, 13B and 70B; GPU tests use H100 and Llama2 7B. CPU execution is optimized with Intel AMX and IPEX.

Measured confidential-mode overhead is moderate in the studied workloads, but configuration and workload intensity matter. The CPU comparison includes virtualization tax; batching, input length, huge pages and socket choices alter the result. A CPU can be economically preferable when the GPU would be poorly utilized, while longer input and greater batching erode that advantage. The study's rental-price calculation uses historical spot rates and a fixed memory allocation rather than observing a customer's bill.

Classifier-attestation question, this is evidence about the cost of placing serving inside a protected execution boundary. It does not establish the extra cost of a classifier, hashing loaded weights, producing per-response evidence or preventing uncovered release paths. Those components need their own measurements. Its 2025 H100 topology limitations should also be dated: they are not a universal statement about newer Blackwell systems.

## Key numbers

- H100 4–8% throughput overhead: f1.
- CPU headline under 10% throughput and 20% latency overhead (Abstract); specific configurations vary.
- Cost comparison fixed 128 GB CPU RAM; CPU advantage converges by batch 128 (f2–f3).
- RAG 6–7% degradation: f4.

## Methods and limits

Configuration-specific academic study; cost is modelled from dated prices. Does not benchmark classifier receipts or prove hostile-host resistance. CPU/GPU compute-price comparison must not be mistaken for the incremental confidential-computing fee.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2509.18886) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

