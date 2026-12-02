---
type: "source"
kind: "paper"
title: "PURE: Using Verified Remote Attestation to Obtain Proofs of Update, Reset and Erasure in low-End Embedded Systems"
author: ["de Oliveira Nunes, Ivan","Eldefrawy, Karim","Rattanavipanon, Norrathep","Tsudik, Gene"]
issued: "2019-11"
publisher: "2019 IEEE/ACM International Conference on Computer-Aided Design (ICCAD)"
link: "https://dx.doi.org/10.1109/ICCAD45719.2019.8942118"
doi: "10.1109/iccad45719.2019.8942118"
edition: "Eight-page author-hosted ICCAD 2019 manuscript; publisher edition not compared"
original: "https://sprout.ics.uci.edu/projects/attestation/papers/pure.pdf"
accessed: "2026-10-20"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PURE: Using Verified Remote Attestation to Obtain Proofs of Update, Reset and Erasure in low-End Embedded Systems

**Provenance.** Imported from dot escher's PURE - Verified Update Reset and Erasure in Low-End Embedded Systems.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. Import qualifications: Omit the draft helper-code proof critique and four-LUT/three-register counts not independently checked; preserve region and hardware bounds.

**Who is behind it.** UCI/SRI authors propose and evaluate their own low-end embedded attestation architecture. The PDF is author hosted; no independent custody or deployment validation checked.

## Facts

- Proof of erasure zeroes a specified memory region and is defined as a special case of proof of update; it does not inventory external copies. Exact excerpt: "a specific memory region on Prv to be erased, i.e., zeroed-out" (Section 7, ProofofErasure). As of ICCAD 2019; Original author report or experiment; not independently replicated. ^f1
- Full software and DMA compromise are modeled, but physical hardware attacks are excluded and the MCU must correctly implement its specification. Exact excerpt: "Physical hardware attacks are out of scope of this paper" (Section 4, adversary/MCUassumptions). As of ICCAD 2019; Original author report or experiment; not independently replicated. ^f2
- Authors report update and erasure runtime at most 1.6% above attestation runtime; this is overhead, not an erasure success rate. Exact excerpt: "at most 1.6% higher" (Section 8, runtimeparagraph). As of ICCAD 2019; Original author report or experiment; not independently replicated. ^f3

## Views

- De Oliveira Nunes and colleagues: Composing erasure, update and reset can reconfigure a remote embedded device. Reasoning: Security reduces to bounded memory attestation and specified hardware behavior, not all-copy custody assurance. Confidence/limits: Not quantified. ^v1

## Summary

PURE builds update, reset and erasure services on VRASED remote memory attestation. Erasure means zeroing a specified region, under assumptions of hardware correctness and exclusion of physical attacks. The low-end device evaluation reports update and erasure runtime at most 1.6% above attestation. These are bounded device properties and costs, not a measured success probability for physical erasure. The work supplies evidence about state-change proofs in constrained systems; its assumptions do not establish that hostile data-center custodians retain no copies elsewhere or that model retirement is permanent.

## Key numbers

- Authors report update and erasure runtime at most 1.6% above attestation runtime; this is overhead, not an erasure success rate. (Section 8, runtimeparagraph).

## Methods and limits

Selected abstract, Sections 4 and 7, and Section 8 runtime paragraph read; no formal proof, artifact, FPGA experiment, table image or publisher-edition comparison.

## Other versions and related editions

- https://doi.org/10.1109/ICCAD45719.2019.8942118
