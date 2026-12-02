---
type: source
kind: paper
title: "JustSTART: How to Find an RSA Authentication Bypass on Xilinx UltraScale(+) with Fuzzing"
author: ["Ender, Maik", "Hahn, Felix", "Fyrbiak, Marc", "Moradi, Amir", "Paar, Christof"]
issued: 2024-03-12
publisher: "IACR Transactions on Cryptographic Hardware and Embedded Systems"
link: "https://doi.org/10.46586/tches.v2024.i2.426-450"
doi: "10.46586/tches.v2024.i2.426-450"
arxiv: "2402.09845"
accessed: 2026-10-15
license: "https://creativecommons.org/licenses/by/4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# JustSTART: How to Find an RSA Authentication Bypass on Xilinx UltraScale(+) with Fuzzing

**Provenance.** Read the published CC BY paper, especially §§5.2–6, following FPGA configuration-attack searches. DOI helper matched. Other version: https://arxiv.org/abs/2402.09845. Full text: JustSTART - RSA authentication bypass on UltraScale FPGAs - Full text.

**Who is behind it.** Max Planck Institute for Security and Privacy and TU Darmstadt hardware-security researchers; DFG/CASA support disclosed. Authors also developed Starbleed: these are distinct demonstrations from an overlapping research group.

## Facts

- A configuration-port or stored-bitstream attacker can run "arbitrary plaintext RSA bitstreams" despite RSA-only fuse enforcement (§5.2.3, p.439). As of the 2024 paper; original hardware demonstration. ^f1
- Enforcing encrypted configuration closes this path: "Setting the AES only fuse" prevents the attack (§5.2.3, p.439). As of publication; original configuration-specific result. ^f2
- The targeted fuzzer processed 32,768 cases on KCU116 with the RSA-only fuse enabled: "test cases in 17 hours" (§5.2.4, p.439). As of publication; original discovery measurement, not exploit runtime. ^f3

## Views

- Ender and colleagues recommend combined encryption/authentication enforcement and configuration-engine analysis; they describe the underlying silicon flaw as unpatchable (§§1,5.2). No quantified confidence. ^v1

## Summary

The FPGA buffers a plaintext design in its fabric before checking RSA authentication. An unauthenticated startup sequence activates that design while omitting verification. This is an authentication bypass, without recovery of the AES key. The authors' attempt to extend it into decryption of protected configurations failed (§5.2.5).

## Key numbers

- 32,768 discovery cases over 17 hours; two successful startup cases (§5.2.4; ^f3).

## Methods and limits

Structure-aware fuzzing plus a deliberately invalid-signature design validates the bypass. The attacker must submit an unencrypted configuration, so AES-only fuse enforcement matters. This is not evidence that correctly enforced encryption plus authentication is defeated. No training benchmark or attack on the prototype's Gowin FPGA was performed.

**Library inference.** An inference-only FPGA evaluation must test actual fuse provisioning and startup state transitions, rather than infer immutability from the presence of signature verification.
