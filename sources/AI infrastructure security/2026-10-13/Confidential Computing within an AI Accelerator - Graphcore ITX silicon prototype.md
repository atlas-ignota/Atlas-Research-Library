---
type: source
kind: paper
title: "Confidential Machine Learning within Graphcore IPUs"
author: ["Vaswani, Kapil", "Volos, Stavros", "Fournet, Cédric", "Diaz, Antonio Nino", "Gordon, Ken", "Vembu, Balaji", "Webster, Sam", "Chisnall, David", "Kulkarni, Saurabh", "Cunningham, Graham", "Osborne, Richard", "Wilkinson, Dan"]
issued: 2022-05-18
publisher: "arXiv"
link: "http://arxiv.org/abs/2205.09005"
arxiv: "2205.09005"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
bib-checked: 2026-10-13
---

# Confidential Computing within an AI Accelerator

**Provenance.** Published pp.501–518; [conference PDF](https://www.usenix.org/system/files/atc23-vaswani.pdf) read by hardware reader. Earlier arXiv version, titled Confidential Machine Learning within Graphcore IPUs, is the same work. Bibliographic metadata verified with the supplied bib helper on 2026-10-13.

**Who is behind it.** Microsoft Research/Graphcore collaboration developing and evaluating the accelerator; supplier participates in its own prototype assessment.

## Facts
- GC 2007 nm design "taped out in 2020" (p.502); May 2020 development board, <1% ASIC area for extensions and ~900 MB on-chip SRAM (pp.501–503). As of publication; original hardware design account. ^f1
- End-to-end ResNet training overhead spans 3–58%; ResNet110 takes "1123" versus 1089 seconds (p.511, end-to-end evaluation). As of 2023; original measurement including setup costs. ^f2
- Prototype bootloader "does not measure the IPU binary after decryption" (p.511); single-IPU software, external root of trust, unencrypted inter-IPU links and no secure resumption (§8). Original disclosed implementation limits. ^f3

## Views
- Authors regard ITX as a hardware feasibility demonstration needing significant work for production. Physical probes are excluded; no SL5 appliance claim is established. ^v1

## Summary
ITX is stronger readiness evidence than emulation because its security extensions reached fabricated accelerator silicon and a development board. The paper quantifies silicon-area impact and evaluates real workloads. It demonstrates that an accelerator vendor can incorporate confidential-computing mechanisms with a relatively small area footprint.

That result should remain separate from the maturity of the surrounding system. The disclosed software prototype uses one device, trusts a discrete external root of trust and lacks encrypted inter-device links and secure resumption. Its bootloader also omits a post-decryption binary measurement. These are material limits for the current SL5 accelerator-domain design.

The abstract's small-overhead headline needs the end-to-end measurements beside it. Initialization, attestation, launch and termination dominate shorter workloads; the reported ResNet examples span 3–58%. Library inference: an adopter's cost model needs its actual serving/training lifecycle, not one selected long-running benchmark or ASIC-area percentage.

The 2020 tapeout and 2023 publication establish dated artifacts; their interval does not disclose how long design or production engineering took. Nor does an area percentage translate directly into dollar development or manufacturing cost. The remaining task would involve a supported multi-device design, measured workload integrity, physical protections, provisioning and acceptance tests. This work supplies evidence that part of the hardware engineering is feasible, while leaving a complete delivered inference system and its schedule unestablished.

## Key numbers
- <1% ASIC area; ~900 MB SRAM;2020 tapeout (f1).
- End-to-end3–58%;1123/1089s≈3.1% for ResNet110 (f2).

## Methods and limits
Hardware prototype and measured neural workloads. Single-device implementation; physical probes excluded. Missing binary measurement prevents overreading attestation. No exact R&D-start date, dollar cost or production delivery commitment.
