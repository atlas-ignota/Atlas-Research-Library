---
type: source
kind: paper
title: "Concordia: JIT-Compiled Persistent-Kernel Checkpointing for Fault-Tolerant LLM Inference"
author: ["Gan, Yuhang", "Yang, Yiwei", "Li, Yuyi", "Gao, Xiangyu", "Wang, Yichen", "Jiang, Rain", "Ding, Xiaoning", "Quinn, Andi", "Qian, Chen"]
issued: 2026-06-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.23521"
original: "https://arxiv.org/html/2606.23521v1"
doi: "10.48550/arXiv.2606.23521"
arxiv: "2606.23521"
edition: "Version 1, submitted 2026-06-22 16:06:11 UTC"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2606.23521v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Concordia - Cooperative Checkpointing Is Not Enforced GPU Freeze.md"
---

# Cooperative checkpointing is not enforced freeze

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

Original v1 HTML read.

## Who is behind it

UC Santa Cruz, UC Davis, Washington and ByteDance authors evaluate their own runtime; independent replication not established.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.
Authors' prototype, as of 2026-06-22:

- Capture uses "explicit region registration"; temporary activations may be omitted (§3.3). ^f1

- The persistent worker is a "trusted control loop" under fail-stop assumptions (§3.1). ^f2

- Trigger submission is below 0.1 μs (Table 7), versus "11 ms per boundary" for two-GPU checkpointing (§5.5). ^f3

- "Total recovery:" is about 1.5 seconds, including detection, isolation, restoration and reintegration (§5.8). ^f4

## Views

Gan et al. advocate GPU-resident recovery. Analyst weighting: prototype, not enforcement, evidence. ^v1

## Summary and methods limits

Safe-point instrumentation is cooperative; unpatchable kernels wait for completion. Registered weights, KV mappings and mutable regions feed committed DRAM/CXL deltas (§§3–4). NCCL boundaries supply consistency opportunities, but the paper does not demonstrate a globally atomic adversarial snapshot. Its two-GPU PCIe evaluation establishes neither whole-device freeze latency nor forensic completeness; Byzantine worker corruption is excluded (§7.5). ^v2
