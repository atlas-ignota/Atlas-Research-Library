---
type: source
kind: paper
title: "TrainMover: An Interruption-Resilient Runtime for ML Training"
author: ["ChonLam Lao", "Jiaqi Gao", "Jiamin Cao", "Zhipeng Zhang", "Pengcheng Zhang", "Jiangfei Duan", "Zhilong Zheng", "Yu Guan", "Yichi Xu", "Yong Li", "Zhengping Qian", "Aditya Akella", "Minlan Yu", "Ennan Zhai", "Dennis Cai", "Jingren Zhou"]
issued: 2026-07
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/osdi26/presentation/lao"
original: "https://www.usenix.org/system/files/osdi26-lao.pdf"
edition: "20th USENIX Symposium on Operating Systems Design and Implementation (OSDI 26), Seattle, WA, pp. 2047–2064; ISBN 978-1-939133-55-7"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "Cyber and infrastructure resilience"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "dot escher"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://www.usenix.org/system/files/osdi26-lao.pdf"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/TrainMover - Measured Recovery and Projected Savings.md"
---

# Measured recovery and projected savings

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-c.json.

Original methods, evaluation and discussion read; graph images unavailable.

## Who is behind it

Alibaba, Harvard and UT Austin authors evaluate their runtime (p.2047). Commercial throughput interest is an analyst inference, not independent validation.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- At 1,024 GPUs, planned-migration downtime remains "below 20 seconds"; unexpected-recovery downtime is "below 30 seconds" (§8.2, p.2056). ^f1

- Advertised 64K savings, 55% and 1.4 million GPU-hours/week, are "projected", using fixed downtime, Meta failure inputs and a two-minute infrastructure allowance (pp.2047, 2057). ^f2

- Modified Megatron-LM/PyTorch/NCCL cooperate on recorded-communication warmup, delta reconnection and transfer of "model and optimizer states" (§§4–7, pp.2051–2055). ^f3

- Fast unexpected recovery uses warmed standby and surviving state or "remote storage checkpoints"; workers may roll back (§3, p.2050; §7, p.2055). ^f4

## Views and limits

Instant fault localization/isolation is assumed (p.2049). Symmetry/determinism matter; fuller dynamic-model support remains future work (pp.2052, 2060). Analyst assessment: neither hostile-GPU containment nor arbitrary process-state preservation is demonstrated. ^v1

## Summary

At 1,024 GPUs, planned-migration downtime remains below 20 seconds; unexpected-recovery downtime is below 30 seconds (§8.2, p.2056). Advertised 64K savings, 55% and 1.4 million GPU-hours/week, are projected, using fixed downtime, Meta failure inputs and a two-minute infrastructure allowance (pp.2047, 2057). Instant fault localization/isolation is assumed (p.2049). Symmetry/determinism matter; fuller dynamic-model support remains future work (pp.2052, 2060). Analyst assessment: neither hostile-GPU containment nor arbitrary process-state preservation is demonstrated.

## Methods and limits

Instant fault localization/isolation is assumed (p.2049). Symmetry/determinism matter; fuller dynamic-model support remains future work (pp.2052, 2060). Analyst assessment: neither hostile-GPU containment nor arbitrary process-state preservation is demonstrated.
