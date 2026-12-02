---
type: source
kind: paper
title: "PixelVault: Using GPUs for Securing Cryptographic Operations"
author: ["Vasiliadis, Giorgos", "Athanasopoulos, Elias", "Polychronakis, Michalis", "Ioannidis, Sotiris"]
issued: 2014-11-03
publisher: "Proceedings of the 2014 ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/2660267.2660316"
doi: "10.1145/2660267.2660316"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
bib: verified
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: unreviewed
standing: noncanonical
---

# PixelVault: Using GPUs for Securing Cryptographic Operations

## Provenance
Read [author PDF](https://www3.cs.stonybrook.edu/~mikepo/papers/pixelvault.ccs14.pdf), especially §§3–4 and §7, following the later GPU-security critique. DOI helper verifies the work but shortens its title to PixelVault; full title taken from the document.

## Who is behind it
FORTH-ICS/University of Crete and Columbia security researchers. Defensive cryptographic prototype, not malware or a field incident; authors evaluate their own design.

## Facts
- Design uses a "kernel that runs indefinitely" (§3, p.3); its implementation must "disable the GPU kernel execution timeout" (§4.1, p.4). As of 2014; original GTX480/Fermi mechanism. ^f1
- The host can deny service by "sending a PCIe reset" (§7, p.10). Same edition; explicit host-control concession. ^f2
- Authors state "registers are erased upon termination" (§7, p.10); §4.2, p.5 describes reset followed by register-reading checks. Same edition; original confidentiality test, not resistance to being stopped. ^f3

## Views
The authors seek confidentiality despite host compromise, expressly putting denial of service outside scope (§7). Their architectural security assumptions were subsequently challenged by [[Understanding the Security of Discrete GPUs]]. ^v1

## Summary
PixelVault keeps cleartext keys in GPU registers and continuously services requests from shared host memory. Its long-running kernel relies on disabling the ordinary timeout and using another CUDA stream for transfers.

The paper does not claim that the host cannot stop the computation. It concedes killing, suspension, PCIe reset and re-enabling timeouts. Its security objective is losing secrets safely when stopped, followed by trusted rebootstrap, rather than preserving a stopped process for investigation.

This is an important early persistent-kernel mechanism with a sharply limited architecture scope. It should not be carried forward as a present-day claim of GPU isolation from host control.

## Key numbers
GTX480 and CUDA 4.2 prototype; no hostile-stop bound.

## Methods and limits
Controlled confidentiality/performance experiments. Reset/register-residue checking did not test a malicious kernel resisting reset, nor full runtime preservation. Full text unavailable: first-page notice says server republication "requires prior specific permission".
