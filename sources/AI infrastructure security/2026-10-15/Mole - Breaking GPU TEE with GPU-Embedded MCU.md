---
type: source
kind: paper
title: "Mole: Breaking GPU TEE with GPU-Embedded MCU"
author: ["Lu, Hongyi", "Deng, Yunjie", "Mertoguno, Sukarno", "Wang, Shuai", "Zhang, Fengwei"]
issued: 2025-11-19
publisher: "Proceedings of the 2025 ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3719027.3744823"
doi: "10.1145/3719027.3744823"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Mole: Breaking GPU TEE with GPU-Embedded MCU

## Provenance
Read the [author-hosted CCS 2025 PDF](https://hongyi.lu/papers/mole-ccs25.pdf): introduction, design/threat-model, experimental setup, evaluation, countermeasures and funding; a parallel reader read it too. DOI helper verified this work; registered title contains XML scp markup removed here. Registered publication date is November 19, while conference dates in PDF are October 13–17. Mole - Breaking GPU TEE with GPU-Embedded MCU - Full text.

## Who is behind it
SUSTech, HKUST and Georgia Tech security researchers. NSFC, Ant Group and Hong Kong RGC support disclosed. Authors evaluate their own exploit; no independent replication performed here.

## Facts
- Vulnerable shim designs are "academic prototypes" (§3.2, PDF p.5). Malicious privileged host software can load MCU firmware outside their trusted shim. Original CCS 2025 analysis. ^f1
- Mole is "not applicable" to VM-style GPU TEEs (§3.3, p.5). Experiment targets StrongBox on RK3588; findings validated on Pixel 8. CAGE/MyTEE applicability uses code/design analysis and author acknowledgment (§4, pp.5–6). Same edition; original experiments, not three production deployments. ^f2
- NVIDIA/AMD MCU verification was "not yet bypassed" (§7.1, p.9). Same edition; original stated limit. No commercial H100 confidential-computing break demonstrated. ^f3
- Full neural-weight extraction averaged "40.5 MB/s" (§7.3.2, Table 6, p.11). Four small networks tested: LeNet5, SqueezeNet, MobileNetv1 and YOLOv4-tiny; AES-key extraction and output substitution also demonstrated (§7.2). Same edition; original controlled measurements. ^f4

## Views
Authors recommend protecting firmware management, authenticating firmware and preventing changes after checking it (§9.2). Merely moving this responsibility into the trusted shim increases its size and audit burden; no quantified confidence in mitigation efficacy. ^v1

## Summary
Mole exposes a gap in reducing a GPU TEE's trusted code to selected driver routines: the supposedly harmless initialization code loads a persistent, privileged device controller. Memory and interrupt protections applied to the host and GPU tasks fail to constrain that MCU. An attacker controlling host software can therefore arrange for the MCU to copy protected data or replace results after the TEE starts.

The experiments demonstrate actual loss of secrecy and integrity under an academic isolation design on real Arm hardware. They are valuable evidence against assuming that hidden controllers are outside the security boundary. They do not establish that a commercial NVIDIA GPU accepts attacker firmware, or that VM-style designs with the full driver inside the protected guest suffer this same attack.

The transferable question is which processor controls each initialization, update and runtime-management operation, and whether a compromised administrator can reach it. Published architecture boundaries and a small trusted shim should be tested against that complete inventory. Signed boot firmware and protected runtime storage address different portions of the problem.

## Key numbers
- 40.5MB/s mean across four model-extraction cases (Table 6; f4); no frontier-weight theft or cloud exploitation rate.
- RK3588 attack platform and Pixel 8 validation (§4; f2). Design applicability to CAGE/MyTEE is not additional hardware replication.

## Methods and limits
Reverse engineering and controlled exploitation; privileged host/kernel adversary. The actual experimental target is StrongBox; commercial CC and VM-style GPU TEEs are outside the demonstrated result. No independent post-mitigation test, production deployment or containment latency.
