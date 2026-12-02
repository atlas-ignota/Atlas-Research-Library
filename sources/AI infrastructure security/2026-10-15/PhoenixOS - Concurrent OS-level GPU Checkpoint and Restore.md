---
type: source
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "PhoenixOS: Concurrent OS-level GPU Checkpoint and Restore with Validated Speculation"
author: ["Wei, Xingda","Huang, Zhuobin","Sun, Tianle","Hao, Yingyi","Chen, Rong","Han, Mingcong","Gu, Jinyu","Chen, Haibo"]
issued: "2025-10-12"
publisher: "Proceedings of the ACM SIGOPS 31st Symposium on Operating Systems Principles"
link: "https://doi.org/10.1145/3731569.3764813"
doi: "10.1145/3731569.3764813"
tier: 2
---

# PhoenixOS: Concurrent OS-level GPU Checkpoint and Restore with Validated Speculation

**Provenance.** Read author-hosted SOSP 2025 PDF architecture, §§7–8 and AppendixA.3; bib verified DOI metadata. Earlier work is PARALLELGPUOS, arXiv2405.12079v1; repository https://github.com/SJTU-IPADS/PhoenixOS. Earlier version not separately evaluated. No full text: p.1 notice says "to post on servers or to redistribute to lists, requires prior speciﬁc permission".

**Who is behind it.** Shanghai Jiao Tong University/IPADS and National University of Singapore researchers benchmark their prototype. Singularity baseline is their own tuned reimplementation.

## Facts

- Reported "downtime" for moving Llama2-13B training and Llama3.3-70B inference is3.3/3.7 s (§8.1/Fig.12, pp.1005–1006), versus 10.2/12.35 s baseline. As of October 2025; original measurements. ^f1
- Training checkpoints add a "185 ms" stall for Llama2-13B, versus 3.2 s baseline with 6.9 s iterations (§8.1/Fig.11). Same date; original incremental application overhead, not checkpoint duration. ^f2
- Servers have "eight" A800 80 GB GPUs each and 100 Gb/s RDMA (§8, p.1005). Same date; original setup. ^f3

## Views

- Wei and colleagues propose validated speculation about kernel accesses for concurrent capture/restore. Their confidence comes from evaluated applications, not malicious kernels or independent replication. ^v1

## Summary

PhoenixOS overlaps copying with execution, using software copy-on-write or recopy for GPU buffers and instrumented validation of speculative read/write sets. On-demand restore and pre-created GPU contexts reduce startup delay. CPU capture integrates with CRIU, and checkpoints can move directly through RDMA.

Its short stalls measure interrupted useful work. They do not measure emergency request-to-cessation: during much of checkpoint creation the application intentionally continues running. The185 ms result subtracts training times with/without checkpoints and normalizes per iteration; it is not a cluster freeze time.

Cross-machine migration downtime is relevant to preservation, but this study moves applications from one server to another. Multiple GPUs per application do not establish capture of a job spanning many servers. The system requires installed interception, binary instrumentation and trusted host services. It reconstructs execution state rather than documenting complete GPU microstate acquisition or an immutable evidence record.

## Key numbers

- §8.1/Fig.12: 3.3/3.7 s migration downtime versus reimplemented baseline 10.2/12.35 s; ^f1.
- Introductory summary separately reports Llama2-13B inference9.8→2.3 s; a different workload.
- §8.1: 185 ms incremental training stall, ^f2. AppendixA example uses a different6.3 s iteration and 2.3 GB copied.

## Methods and limits

A800/CUDA 11.3, host-memory checkpoints,100 Gb/s RDMA. No hostile-host or many-node freeze experiment. Metric/baseline differ from original Singularity. Publication notice prevents a library full-text copy.
