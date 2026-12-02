---
type: source
kind: paper
title: "Guardain: Protecting Emerging Generative AI Workloads on Heterogeneous NPU"
author: ["Dhar, Aritra", "Thorens, Clément", "Lazier, Lara Magdalena", "Cavigelli, Lukas"]
issued: 2025-05-12
publisher: "2025 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/SP61157.2025.00221"
arxiv: "2407.11888"
accessed: 2026-10-14
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: proceedings-article
bib-checked: 2026-10-14
doi: "10.1109/sp61157.2025.00221"
license: "https://doi.org/10.15223/policy-029"
---

# Guardain: Protecting Emerging Generative AI Workloads on Heterogeneous NPU

**Provenance.** [Version1 HTML](https://arxiv.org/html/2407.11888v1) read by hardware reader, especially design/implementation/evaluation. The first-submission bibliography and final-publication bibliography have now been verified with the prescribed helper. Shared SL5 standard cites the paper but has no dedicated note.

**Who is behind it.** Huawei Zurich Research Center/ETH Zurich-affiliated authors evaluating a vendor NPU architecture. No independent physical-security assessment.

## Facts
- Real Ascend910A implementation changes firmware, driver, runtime and PyTorch adapter; "requires no hardware changes" (§3). Host DMA access is revoked before decryption and restored only after output encryption; operator binaries and task order are authenticated (§§5.2–5.4,8.1). As of July 2024; original prototype. ^f1
- Llama inference reports "less than 0.1% overhead" at "a batch size of one" (§8.2.2). GPT-Neo50-token case is16.03%, versus 0.91% at 2K tokens. Same date; original measurements, workload-dependent. ^f2
- Test NPU has "32GB HBM"; 13B models exceed memory above 2K context (§3, Fig. 2 and memory-footprint discussion). Same date; original configuration/limit. ^f3

- NanoGPT-162M training on Tiny Shakespeare uses batch size 4 and reports "0.16%" overhead (§8.2.3, physical PDF p.13). As of final 2025 edition; original authors' measurement, not independent replication. ^f4

- The authors identify "lack of scale-out" as a limitation (§6, physical PDF p.10); multi-device parallelism and inter-device encryption require further engineering. Same edition; original system boundary. ^f5

- Approved operator-code bugs that copy model parameters into the data recipient's output are "out of the scope" (§7, physical PDF p.11). Same edition; original threat-model exclusion. ^f6

## Views
- Authors propose accelerator-controlled isolation as protection against an untrusted host, conditional on trusted NPU hardware; no physical-tamper or deployment assurance established. ^v1

## Summary
The paper provides a concrete prototype for a particularly important SL5 interface. Host software cannot simply retain a DMA mapping while plaintext weights are processed. Device firmware controls the mapping transition, checks the computation sequence and encrypts data before restoring host access. That reaches beyond generic attestation of a machine's identity and configuration.

The measured overhead is workload dependent. Small Llama batch-one inference appears inexpensive in the reported comparison, while short GPT-Neo generation shows materially higher overhead. The 32 GB test configuration also constrains model/context combinations. None of these figures establish a frontier-scale deployment cost.

Library inference: the sequence check is useful because authorized individual kernels can still compose into an unauthorized export operation. An acceptance target should preserve that property under the exact serving runtime, model-management operations and firmware updates that the adopter needs. Scaling to multiple devices adds peer-authentication, communication and provisioning obligations which this note does not establish.

This prototype changes the engineering-readiness assessment: device-controlled memory access and workload-sequence integrity have been implemented on real hardware. It does not close physical tamper resistance, side channels or denial of service, all of which lie outside the demonstrated guarantee. No production release, development duration or dollar budget was recovered. A developer would need vendor cooperation and a supported integration rather than infer that paper publication makes the complete function commercially purchasable.

## Key numbers
- Llama batch 1 <0.1%; GPT-Neo50-token16.03%,2K0.91% (§8.2.2; f2).
- 32 GB HBM,13B context limit above 2K (§8; f3).

## Methods and limits
Real-device prototype/evaluation; single-tenant configuration. NPU hardware trusted; side channels and DoS excluded. No physical attack, independent OC5 exercise, project budget or build schedule.

## Final 2025 edition and source check

This work was published as *Guardain: Protecting Emerging Generative AI Workloads on Heterogeneous NPU*, DOI [10.1109/SP61157.2025.00221](https://doi.org/10.1109/SP61157.2025.00221). Dhar's [publication page](https://aritradhar.github.io/) calls GuardAIn "internally known as Ascend-CC" in its March 10, 2025 announcement. This is the same work, not a second source. The registered publication date is 2025-05-12; the July 2024 date above refers to the preprint. codex-1 checked the final author-hosted PDF's training evaluation, scale-out limit, and operator threat-model boundary on 2026-10-14.

The final edition adds training measurements without establishing frontier-scale training cost or multi-device deployment readiness. Host-independent task authentication and execution integrity do not establish that approved operator code is safe. NPU hardware remains trusted, and side channels and denial of service are excluded. Huawei/ETH authors evaluate their own vendor platform.

The earlier preprint full text remains linked above. Final camera-ready edition: Ascend-CC - GuardAIn final 2025 - Full text. The infrastructure-security agenda's abstract-only lead should be reconciled with this final-version reading; no agenda was changed by this importer.

## Reproducibility boundary — 2026-10-15 — codex-1 — gpt-6 (Codex)

### Provenance
Read final camera-ready PDF's Appendix A.4 and B in a fresh fetch-source copy, with parallel primary-paper reading. No second Guardain note: DOI10.1109/SP61157.2025.00221 and arXiv2407.11888 identify this existing work.

### Facts
- The S&P program committee's meta-review states implementation/source "will not be made available publicly" (Appendix A.4, PDF p.17); authors provide no response to this concern (Appendix B). As of final 2025 edition; original included peer-review text. ^f-c1-20261015-oob-1

### Views
The committee identifies reproducibility as a concern but accepts this tradeoff for an industry submission. Library inference: the published prototype supports engineering feasibility, while independent verification requires access or reimplementation. This is not a demonstrated containment instrument or an auditable production release. ^v-c1-20261015-oob-1
