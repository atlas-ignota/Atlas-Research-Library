---
type: source
kind: paper
title: "Key Extraction Using Thermal Laser Stimulation"
subtitle: "A Case Study on Xilinx Ultrascale FPGAs"
author: ["Lohrke, Heiko", "Tajik, Shahin", "Krachenfels, Thilo", "Boit, Christian", "Seifert, Jean-Pierre"]
issued: 2018-08-16
publisher: "IACR Transactions on Cryptographic Hardware and Embedded Systems"
link: "https://doi.org/10.46586/tches.v2018.i3.573-595"
doi: "10.46586/tches.v2018.i3.573-595"
accessed: 2026-10-15
license: "https://creativecommons.org/licenses/by/4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Key Extraction Using Thermal Laser Stimulation: A Case Study on Xilinx Ultrascale FPGAs

**Provenance.** Read published TCHES PDF §§3–6, following Starbleed/JustSTART citations. Helper verifies title/authors/date/DOI; it omits the subtitle, retained separately above. The PDF prints older DOI 10.13154/tches.v2018.i3.573-595 for the same work. Other version: https://eprint.iacr.org/2018/717; helper fetch of that PDF returned 403, while the publisher OA route succeeded. Full text: Thermal laser key extraction from UltraScale FPGA BBRAM - Full text.

**Who is behind it.** TU Berlin semiconductor/security researchers and University of Florida; primary failure-analysis experiments. Physical-security expertise, not a study of training workloads.

## Facts

- Researchers recovered the bitstream's "256-bit AES key" from battery-backed SRAM (abstract; §§5.3–5.4). As of 2018; original UltraScale XCKU040 demonstration. ^f1
- During acquisition the FPGA is "powered down except for the battery backup voltage" (§4.2, p.582). Original experimental condition: normal powered-on protections are not continuously operating. ^f2
- After roughly seven hours of localization/mapping, a key could be extracted in "less than 15 minutes" (§5.5, p.586). Original timing; excludes acquiring the laboratory equipment. ^f3

## Views

- Lohrke and colleagues argue protection must remain effective while the main device is off; they propose and prototype a low-power BBRAM countermeasure (§6). No probability of general resistance is established. ^v1

## Summary

Optical stimulation plus backup-supply current measurement exposes stored key bits without running normal FPGA computation. Known-key profiling establishes the layout; the final target measurement is decoded using that knowledge. This is a different failure mechanism from configuration-parser attacks.

## Key numbers

- Seven tested contents—five random keys, all-zero and all-one—were correctly decoded (§5.4, p.586).
- About seven hours profiling and under 15 minutes subsequent extraction (§5.5; ^f3).

## Methods and limits

Laser-scanning microscope/current amplifier, bare-die flip-chip device with accessible backside; no substrate thinning needed for this package. Other packages complicate access and continuous backup power (§§4,6.2). Key obfuscation changes what is learned; recovering an AES decryption key alone does not forge an independently enforced RSA signature (§6.1). No training or arbitrary-circuit benchmark.

**Library inference.** A state-owner evaluation needs optical/key-storage attacks and powered-off states. Key recovery, accepted malicious configuration and useful training throughput are three distinct endpoints.
