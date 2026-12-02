---
type: source
kind: paper
title: "The Forgotten Threat of Voltage Glitching: A Case Study on Nvidia Tegra X2 SoCs"
author: ["Bittner, Otto", "Krachenfels, Thilo", "Galauner, Andreas", "Seifert, Jean-Pierre"]
issued: 2021-08-13
publisher: "arXiv"
link: "https://arxiv.org/abs/2108.06131"
doi: "10.1109/FDTC53659.2021.00021"
arxiv: "2108.06131"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Forgotten Threat of Voltage Glitching: A Case Study on Nvidia Tegra X2 SoCs

**Provenance.** Read arXiv v2, especially §§IV,VI–VIII, following accelerator fault/debug searches. Helper verifies preprint metadata; document identifies its FDTC 2021 accepted-author edition. DOI identifies that conference version. No full-text reproduction: p.1 requires permission for redistribution, saying "Permission from IEEE must be obtained".

**Who is behind it.** TU Berlin, Fraunhofer SIT and an independent researcher; Einstein Foundation support disclosed. Primary laboratory attack with NVIDIA disclosure; later-device mitigation claims are the authors' account of NVIDIA's response.

## Facts

- Voltage faults reopened a manufacturing UART loader and enabled "execute code in the Secure/TZ mode" (§VII-A, p.10). As of 2021; original Tegra X2 demonstration. ^f1
- After an approximately eight-hour initial search, a narrowed search activated the interface "within less than ten seconds" (§VI-D4, p.10). Original measurement on the prepared test device; excludes initial discovery and setup. ^f2
- Authors extracted boot-ROM contents and decryption material, then decrypted the next-stage image: "decrypt the MB1 binary" (§VI-E, p.10). Original experiment; not merely a crash or model-output corruption. ^f3

## Views

- Bittner and colleagues recommend complementary fault detection and execution hardening; board shielding raises effort but a physical owner might use a custom board (§VII-B). No quantified confidence. ^v1

## Summary

The bypass targets the interpretation of security fuses during boot, rather than cryptographic mathematics. Once the hidden loader is available, unsigned code has privileged access before protections are established. A persistent implant that repeats the fault is discussed, rather than demonstrated as a deployed product compromise.

## Key numbers

- Initial successful search about eight hours; subsequent narrow-window attempts under ten seconds (§VI-D4; ^f2).

## Methods and limits

Modified Jetson TX2 board, reverse engineering and voltage injection. This establishes a Tegra X2 boot/debug failure, not a modern H100, arbitrary fixed-function-ASIC rewiring, or a training-rate bound. Authors report newer Tegra countermeasures; these were not tested.

**Library inference.** A gate implemented by a boot microcontroller can fail despite one-time fuse storage. Certifying an on-chip limit requires testing faulted enforcement and recovery, then measuring the capabilities actually exposed.
