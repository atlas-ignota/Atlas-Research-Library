---
type: "source"
kind: "paper"
title: "TunneLs for Bootlegging: Fully Reverse-Engineering GPU TLBs for Challenging Isolation Guarantees of NVIDIA MIG"
author: ["Zhang, Zhenkai","Allen, Tyler","Yao, Fan","Gao, Xing","Ge, Rong"]
issued: "2023-11-15"
publisher: "Proceedings of the 2023 ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3576915.3616672"
doi: "10.1145/3576915.3616672"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["GPU container and managed-AI isolation failures"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# TunneLs for Bootlegging: Fully Reverse-Engineering GPU TLBs for Challenging Isolation Guarantees of NVIDIA MIG

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/TunneLs for Bootlegging - Covert Communication Across MIG Instances.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Public author PDF, 15-page ACM CCS 2023 paper. The bibliography helper returned underline markup and line breaks inside the correct title; the title is normalized against the document heading.

**Who is behind it.** Zhang/Ge Clemson; Allen UNC Charlotte; Yao UCF; Gao Delaware. University researchers' own experiments; no independent replication.

## Facts

- Cloud test involved A, B and C co-resident on one A100; victim B program already contains the sender. Exact excerpt: "whose GPU program has been implanted with the sender" (5.3, PDF p.11). As of 2023 experiments. Original experiment and threat-model assumption. ^f1
- At no added delay, idle baseline is 31.36 kbps/0.23% average error; when victim B trains ResNet-50, 25.42 kbps/0.47% average error. Exact excerpt: "B trains a ResNet-50 model on the CIFAR-100 dataset" (Table 3, PDF p.11, baseline top rows and B-training bottom rows). As of 2023 experiments. Original table; row/column alignment checked via layout-preserving PDF extraction. ^f2

## Views

- Zhang and colleagues challenge the assumption that MIG partitions every relevant memory structure and propose a mitigation. Their historical experiment is not evidence of current fleet exposure or present patch status. ^v1

## Summary

The paper reports cross-instance covert communication on a shared GPU and evaluates it in a commercial-cloud setting. The threat model matters as much as the throughput result: the victim tenant’s program already contains the sender. This is not a demonstration that arbitrary unmodified victim workloads leak their plaintext. The sampled table distinguishes idle operation, another co-tenant’s training and the victim tenant’s own training; layout-preserving PDF extraction was used to prevent their throughput/error values being swapped. The results are bounded by the tested 2023 platform and workload configuration. The import did not reproduce the channel, retain operational attack instructions in this note or establish current mitigation deployment. Its relevance is the empirical failure of a particular isolation assumption and the need to specify co-residency and cooperating-code requirements when assessing GPU separation.

## Key numbers

- Cloud test involved A, B and C co-resident on one A100; victim B program already contains the sender. (see [[#^f1]]).
- At no added delay, idle baseline is 31.36 kbps/0.23% average error; when victim B trains ResNet-50, 25.42 kbps/0.47% average error. (see [[#^f2]]).

## Methods and limits

Read abstract/bylines/license, threat model, cloud experiment and mitigation. PDF p.11 checked with pdftotext -layout; web screenshot did not return viewable image. No exploit operational steps retained. No current patch/fleet status established.

## Source and versions

- https://casrl.ece.ucf.edu/wp-content/uploads/2023/05/2023-ccs.pdf
