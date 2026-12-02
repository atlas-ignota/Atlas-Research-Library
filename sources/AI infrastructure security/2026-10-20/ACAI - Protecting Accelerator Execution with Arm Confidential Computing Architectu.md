---
type: "source"
kind: "paper"
title: "ACAI: Protecting Accelerator Execution with Arm Confidential Computing Architecture"
author: ["Sridhara, Supraja","Bertschi, Andrin","Schlüter, Benedict","Kuhne, Mark","Aliberti, Fabio","Shinde, Shweta"]
issued: "2024-08"
publisher: "USENIX Association; 33rd USENIX Security Symposium"
link: "https://www.usenix.org/conference/usenixsecurity24/presentation/sridhara"
arxiv: "2305.15986"
edition: "Published USENIX Security 2024 proceedings, pp. 3423–3440"
original: "https://www.usenix.org/system/files/usenixsecurity24-sridhara.pdf"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Remote attestation of AI inference"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ACAI: Protecting Accelerator Execution with Arm Confidential Computing Architecture

**Provenance.** Imported from dot escher's ACAI - Protecting Accelerator Execution with Arm Confidential Computing Architecture.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Title/byline and selected introduction, invariants, threat model and experimental methods/limitations. The bibliography helper verifies the related arXiv preprint, first submitted May 25, 2023. This note retains the inspected USENIX2024 proceedings title/date/publisher rather than assigning the preprint date to that edition. Import qualifications: Actual read edition is USENIX Security2024 pp. 3423-3440; helper arXiv metadata describes earlier May 2023 preprint. Use page metadata for proceedings edition and explain.

**Who is behind it.** ETH Zurich systems-security authors evaluate their own accelerator-isolation prototype; source byline confirms affiliation, but funding was not checked.

## Facts

- Nine of eleven available Rodinia benchmarks tested; two excluded because they crashed on the unmodified system. Exact excerpt: "Of the 11 available benchmarks, we successfully test 9." (10.1 Experimental Setup). As of 2024-08; Original author evaluation. ^f1
- FVP instruction counts cannot establish deployed Arm CCA wall-clock performance. Exact excerpt: "We do not claim that these performance numbers from the FVP and the board reflect real Arm CCA CPUs." (10.1 Experimental Setup, Arm Board). As of 2024-08; Original methods limitation. ^f2

## Views

- Sridhara et al.: Extend CCA CPU isolation invariants to accelerator identity, ownership and shared mappings. Reasoning: CPU protection alone leaves peripheral access gaps; prototype combines CPU and device protections. Confidence/limits: Prototype feasibility; performance estimates explicitly approximate. ^v1

## Summary

ETH Zurich authors present a principled extension of Arm CCA to PCIe accelerators. Device identity, exclusive ownership and consistent CPU/device mappings structure the design. A simulator prototype and Armv8-board port support existing GPU/FPGA workloads, with nine of eleven Rodinia GPU benchmarks tested after excluding two that already crashed. The simulator is instruction-accurate rather than cycle-accurate; the authors expressly decline to claim the projected measurements reflect real CCA CPUs. This is composition and prototype evidence, not validation of deployed weight custody or erasure.

## Methods and limits

Author-run systems prototype; trusted manufacturers/firmware/guest stack remain assumptions, no production CCA performance. Figures and artifacts unexamined.

## Other versions and related editions

- https://arxiv.org/abs/2305.15986
