---
type: source
kind: paper
title: "The Unpatchable Silicon: A Full Break of the Bitstream Encryption of Xilinx 7-Series FPGAs"
author: ["Ender, Maik", "Moradi, Amir", "Paar, Christof"]
issued: 2021-05-28
publisher: "arXiv"
link: "https://www.usenix.org/conference/usenixsecurity20/presentation/ender"
arxiv: "2105.13756"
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

# The Unpatchable Silicon: A Full Break of the Bitstream Encryption of Xilinx 7-Series FPGAs

**Provenance.** Read the final USENIX Security 2020 paper, especially §§1,3–6, through the publisher PDF. Found through the assigned Starbleed lead. Bibliography helper verifies the later arXiv deposit; frontmatter date/publisher describe that deposit, while the read edition is USENIX 2020, pp.1803–1819. Other version: https://arxiv.org/abs/2105.13756. No second note for that version.

**Who is behind it.** Ruhr University Bochum and Max Planck hardware-security researchers; primary attack research, with vendor disclosure. Findings concern particular FPGA families, not all configuration engines.

## Facts

- The attack needs an encrypted configuration and configuration-port access to a keyed device: "JTAG or the SelectMap" (§6, p.1815). As of the 2020 experiment; original demonstration. ^f1
- The second attack constructs accepted attacker configurations: "encrypt arbitrary bitstreams and generating a valid authentication tag" (§6, p.1815). Original demonstration, not merely confidential-bitstream recovery. ^f2
- Full Kintex-7 XC7K160T recovery took "3 hours and 42 minutes" (§1.1, p.1804; Table 2). As of the experiment; original measurement. ^f3

## Views

- Ender, Moradi and Paar recommend replacing affected silicon for complete protection; board-level key erasure/reset can raise attack costs (§5.2). Confidence is not numerically stated. ^v1

## Summary

Starbleed defeats a scheme that already includes AES encryption and HMAC authentication. Configuration commands act on decrypted data before authentication completes; a persistent configuration register leaks plaintext despite a later failure. The same device becomes an oracle for forging accepted configurations without extracting its AES key.

## Key numbers

- 32 recovered bits per 7.9 ms; 3:42 hours for the tested Kintex-7 configuration (§6/Table 2; ^f3).

## Methods and limits

Experiments validate configuration recovery/forgery, not neural training throughput. Full recovery applies to 7-series; Virtex-6 recovery loses two bits per word. UltraScale(+) is unaffected by this particular attack. No reproduction here.

**Library inference.** A successful arbitrary-configuration bypass would remove an FPGA inference restriction and expose its ordinary programmable resources. Its resulting useful training speed still needs measurement. This does not establish an attack on the Gowin device in [[An inference-only machine - FPGA proof of concept]].
