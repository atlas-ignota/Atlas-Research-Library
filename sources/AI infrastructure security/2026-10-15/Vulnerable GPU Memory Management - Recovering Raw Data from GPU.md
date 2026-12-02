---
type: "source"
kind: "paper"
title: "Vulnerable GPU Memory Management: Towards Recovering Raw Data from GPU"
author: ["Zhou, Zhe","Diao, Wenrui","Liu, Xiangyu","Li, Zhou","Zhang, Kehuan","Liu, Rui"]
issued: "2016-05-21"
publisher: "arXiv"
link: "http://arxiv.org/abs/1605.06610"
arxiv: "1605.06610"
read-edition-link: "https://arxiv.org/pdf/1605.06610"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
imported-from: "inbox/dot escher 2026-10-15/Vulnerable GPU Memory Management - Towards Recovering Raw Data from GPU.md"
status: unreviewed
standing: noncanonical
---

# Vulnerable GPU Memory Management: Towards Recovering Raw Data from GPU

## Provenance
Escher draft checked in arXiv v1 by a parallel reader; importer re-read the adversary, sequential-VM results and reuse notice. Scope covers setup/results/limits rather than a fresh derivation or replication of the reconstruction algorithm. Bibliographic helper matched arXiv 1605.06610. No library full text: p.1 requires permission to republish or post on servers (notice below).

## Who is behind it
Five authors list the Chinese University of Hong Kong; Zhou Li lists ACM Member without an inspected institutional affiliation. The authors test their own method; funding was not established in the inspected passages. Evidence favors a feasibility interpretation, without a deployment-prevalence estimate.

## Facts
- The attacker executes code "under an unprivileged account on the target machine" with access to a discrete GPU's computing API (§3, p.3). Original 2016 threat model; arbitrary external access is not sufficient. ^f1
- A controlled image-loader test says "all of the original images are successfully recovered" at five scales (§5.2, p.8). It uses 29 source images. Extra images are tentatively attributed to concurrent applications; their table-only counts were not visually verified and are omitted here. Original experiment, 2016. ^f2
- Sequential VMs on QEMU 2.4.50 with an R7 250X retained enough data that "25 was completely recovered" of 29 images; two were partial and two missing (§5.3, p.9). The physical host remained powered; restarting it resets the GPU memory. Original local testbed experiment, 2016, not a public-cloud incidence study. ^f3
- The algorithm marks a "potential false-positive" when its inferred component falls below a threshold (§4.3, p.7). This is an internal flag, not a reported aggregate false-positive rate. Original method, 2016. ^f4
- Real-application examples recover "segments of ﬁgures and texts" (§5.5, p.11), rather than a measured model-weight artifact. Content yield depends on application behavior and optional acceleration. Original demonstrations, 2016. ^f5

## Views
- Zhou and colleagues interpret the demonstrations as a warning about isolation of GPU memory (§6). They suggest switching delay explains lower VM recovery, but do not test that explanation independently. No calibrated confidence or modern-hardware generalization is provided. ^v1

## Summary
The paper demonstrates historical recovery of recognizable images and text from residual GPU memory after a victim process or VM exits. The attack uses normal GPU-computing APIs to obtain memory and reconstruct image layout from correlations in pixel data. It assumes local code execution and access to the relevant GPU, with a specific old hardware/software stack.

The controlled image application recovers the 29 source images at multiple sizes. A separate passthrough experiment switches a single physical GPU between sequential VMs, retaining host power throughout. Twenty-five images return completely, two partly and two not at all. That result is a local feasibility test, with different memory-pollution and timing conditions from the concurrent-process case. The authors' suggested timing explanation is a hypothesis.

Application demonstrations return recognizable fragments, not a standardized estimate of total victim-data recovery. Optional GIMP acceleration and selected filters matter. The method has a potential-false-positive flag, without an aggregate rate in the inspected results. Neither these examples nor the controlled image test measures model-weight extraction, current cloud prevalence or modern GPU sanitization. Some extra-image counts appear only in extracted tables; they are intentionally excluded because visual row/column alignment was not confirmed.

## Key numbers
- Controlled source images: 29, tested at five scales (§5.2; f2).
- Sequential VM test: 25 complete, two partial, two missing of 29 (§5.3; f3).

## Methods and limits
Image reconstruction from residual GPU memory on older AMD/Nvidia hardware and Ubuntu 14.04; no importer replication, figure validation, modern-driver test or frontier-model recovery measurement. Registry metadata gives the arXiv edition; no later publication was verified.

## Reproduction notice
"To copy otherwise, to republish, to post on servers or to redistribute to lists, requires prior speciﬁc permission and/or a fee." (p.1, ACM-form notice, including its printed placeholder copyright year.) The note is retained at tier 2 without a full-text copy.
