---
type: source
kind: paper
title: "Benchmarking Confidential Computing Performance on NVIDIA Blackwell GPUs"
author: ["Asad, Amean","Grunseid, Ansgar"]
issued: 2026-08-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.26575"
arxiv: "2608.26575"
accessed: 2026-10-12
license: "arXiv non-exclusive licence to distribute"
tier: 1
areas: ["AI policy and governance","AI capabilities and trajectory"]
topics: ["AI workload verification and covert compute","Remote attestation of AI inference"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Benchmarking Confidential Computing Performance on NVIDIA Blackwell GPUs

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below. Bibliographic fields from bib (verified 2026-10-12); `issued` is the v1 date (27 Aug 2026), while the edition read is v2 (1 Sep 2026; title page dated June 2026; byline affiliation Confidential.ai). Fulltext check 2026-10-12: Facts f1–f2 confirmed against v2 and given page numbers; Facts f3–f6 added. Full text: Blackwell Confidential Computing - Performance Is Not Security Certification - Full text.

**Who is behind it.** Confidential.ai-affiliated authors; commercial incentive to present confidential AI as deployable. This is their own performance study, without independent security assessment.

## Facts

- This single-host performance study does not evaluate security properties, startup or attestation costs. "It does not audit any security property." (§1.3, p. 2). As of 2026-09-01; Original source's statement or analysis. [Source](https://arxiv.org/abs/2608.26575v2). ^f1

- Comparisons between different rows are directional; paired comparisons within a row are controlled. "cross-row comparisons are directional rather than controlled" (§3.2, p. 4). As of 2026-09-01; Original source's statement or analysis. [Source](https://arxiv.org/abs/2608.26575v2). ^f2

- A correctly configured confidential inference stack loses about 1–3% of throughput; stock stacks lose 30–40% through avoidable configurations. "confidential inference on Blackwell achieves low single-digit throughput overhead when the stack is configured correctly, at about 1-3%" (Abstract, p. 1). As of 2026-09-01; Original source's statement or analysis. [Source](https://arxiv.org/abs/2608.26575v2). ^f3

- Confidential training on eight GPUs costs about 10–13%, all from encrypted collective communication. "Eight-GPU CC training costs about 10 to 13%, entirely encrypted collective communication." (§4, p. 7; Table 21, p. 19). As of 2026-09-01; Original source's statement or analysis. [Source](https://arxiv.org/abs/2608.26575v2). ^f4

- NVLink encryption reduces cross-GPU bandwidth by about 10–18% and raises small-write latency about fourfold. "NVLE costs about 11% of Copy Engine bandwidth, about 18% of SM-based bandwidth, and about 10% at the NCCL collective level" (§5.3, p. 10). As of 2026-09-01; Original source's statement or analysis. [Source](https://arxiv.org/abs/2608.26575v2). ^f5

- Under GPU confidential computing, GPUDirect RDMA is unavailable, so cross-node transfers go through the encrypted bounce-buffer path; the authors did not measure multi-node or disaggregated serving. "GPUDirect RDMA is blocked outright once GPU CC is enabled." (§9, p. 20). As of 2026-09-01; Original source's statement or analysis. [Source](https://arxiv.org/abs/2608.26575v2). ^f6

## Views

- Asad, Grunseid locate overhead in host-device and GPU-GPU communication; performance results cannot certify adversarial security. Confidence is not quantified in the checked passages. ^v1

## Summary

The paper measures how much throughput and latency NVIDIA Confidential Computing (CC) mode costs on Blackwell B200 GPUs running inside Intel TDX confidential VMs. Every number comes from a paired run on one eight-GPU host in which only the GPU CC bit and the TDX guest setting change. The authors, from the vendor Confidential.ai, report that a correctly configured stack loses about 1–3% of inference throughput, while stock serving stacks can lose 30–40%.

They trace the cost to two separate mechanisms. First, each kernel submission costs about 12 µs more, because the command channel to the GPU's on-board system processor is encrypted. This is a fixed cost per decode step, and full CUDA graphs plus framework patches (mainly an asynchronous device-to-host copy worker) largely remove it. A synthetic microbenchmark predicts the vLLM serving penalty from the submission count. Second, all cross-GPU NVLink traffic is encrypted, costing about 10–18% of raw bandwidth. How much this matters depends on the share of each step spent in collectives. It is largest for tensor parallelism and short, prefill-heavy requests, and smallest for decode-heavy, long-context serving with expert or data parallelism. On a 229B mixture-of-experts model the pinned penalty is about 3% at TP8 and 1.5% at TP4. Eight-GPU training costs 10–13%. GPU compute, power draw and usable memory are essentially unaffected, apart from a fixed 700 MB reservation. The paper ends with deployment advice.

The paper says plainly that it is a performance study only. It takes the security guarantee as given. It does not test whether the confidential boundary holds against any adversary, and it does not measure attestation or startup costs, cross-node transfer, or prefill/decode disaggregation. It also reports that GPUDirect RDMA is blocked under CC, which makes multi-node confidential deployments harder. The paper is evidence that confidential computing on current NVIDIA hardware can be cheap enough for single-node inference. It is not evidence that the hardware provides verified security, or that the low overhead carries over to multi-node training clusters.

## Key numbers

- About 1–3% inference throughput overhead when correctly configured; 30–40% on stock stacks (Abstract, p. 1) (f3).
- About 12 µs extra per kernel submission (3.45 µs to 15.7 µs); about 31 µs per launch in an eight-GPU CC partition (§5.2, Table 5, p. 8).
- NVLink encryption: about 11% of Copy Engine bandwidth, about 18% of SM-based bandwidth, about 10% at the NCCL level; about 4× latency for small cross-GPU writes (§5.3, Table 8, p. 10) (f5).
- Unpatched overlap-on single GPU: 34.4–38.9% tax (Table 12, §6.2, p. 12); patched: −0.2% to +0.6% (Table 14, §6.4, p. 13).
- MiniMax-M2.7 canonical point (1024-in / 2048-out / concurrency 32): TP8 2.8% and 3.6% in two five-repeat sessions; TP4 1.5% at 94% of TP8 throughput (§7.5, p. 18).
- Eight-GPU training: 1.13× (dense bf16), 1.24× (dense delayed-FP8), 1.11× (MoE) (Table 21, §8, p. 19) (f4).
- Fixed 700 MB VRAM reservation per B200; 183 GB usable in both modes (§4, p. 7; §6.1, p. 11).

## Methods and limits

One physical host (two-socket Intel Xeon 6767P, eight B200 GPUs). Paired CC-on/CC-off runs differ only in the GPU CC bit and the TDX guest object. Multi-GPU arms run one after the other (an all-eight CC-on pass, then an all-eight CC-off pass) on identical disks (§3.1, p. 4). The data cover two serving frameworks at several versions, collected over several weeks, so comparisons across table rows are only directional (§3.2, p. 4). Most surface points are single passes with about ±2 percentage points of run-to-run noise. Only the canonical point is a five-repeat median (§7.5, p. 16). Under CC, CUDA event timing and kernel profiling are disabled, so timing uses the GPU globaltimer or wall-clock throughput (§3.3, p. 5). The patches tested are the authors' own builds (§9, p. 19). Out of scope (§1.3, p. 2): any security property, attestation and confidential-VM startup cost, cross-node transfer/RDMA, and prefill/decode disaggregation. The paper twice points to a limitations section (§1.3, §4) that v2 does not contain. The authors work for a confidential-AI vendor. The headline result agrees with an NVIDIA blog post (ref. [6]), but no independent replication is cited.

## Reading boundary and import check

Two sampled facts and their context plus bibliographic header/landing page; remaining draft facts and underlying cited studies not independently audited.

Two draft facts were rechecked; other draft claims were omitted. Bibliographic and retraction checks done 2026-10-12 (bib verified; not retracted). The full v2 text (23 pp.) was read for the fulltext check.

## Versions and references

arXiv record: [2608.26575](https://arxiv.org/abs/2608.26575); v1 27 Aug 2026, v2 1 Sep 2026 (read). Multiple editions were not assumed to have identical results.
