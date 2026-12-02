---
type: source
kind: report
title: "MoonBounce: the dark side of UEFI firmware"
author: ["Lechtik, Mark","Berdnikov, Vasily","Legezo, Denis","Borisov, Ilya"]
issued: 2022-01-20
publisher: "Kaspersky Securelist"
link: "https://securelist.com/moonbounce-the-dark-side-of-uefi-firmware/105468/"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# MoonBounce: the dark side of UEFI firmware

**Provenance.** Original discoverer report, found through the named case; main article and relevant official reply read. The accompanying technical appendix was not independently reviewed.

**Who is behind it.** Kaspersky threat researchers report their own telemetry and promote firmware-aware security products. Attribution is their assessment.

## Facts
- Kaspersky became aware of compromised firmware "through logs from our Firmware Scanner" ("What happened?"). As of January 2022; original telemetry and firmware analysis. ^f1
- Firmware implantation was "detected in a single case" ("Who were the targets?"); one target controlled transport-technology enterprises. As of January 2022; original observed sample, not fleet prevalence. ^f2

## Views
- Kaspersky recommends to "update the UEFI firmware regularly" and use supported BootGuard/TPM protections ("Conclusion"). It describes clean flashing as harder than disk rebuilding; no completed victim repair is documented. Confidence is not quantified. ^v1

## Summary
Modified CORE_DXE code on motherboard SPI flash propagated execution into Windows memory; disk replacement would not address that storage location. How the firmware was initially infected remained unknown.

## Key numbers
- One firmware case (f2); no measured recovery time or cost.

## Methods and limits
Scanner telemetry, firmware reverse engineering and network artifacts. The introduction says awareness at end-2021, while "Our discovery" says detection in spring 2021; neither gives a recovery interval. An official January 27 reply says the affected system lacked BootGuard and TPM support. No reflash/replacement completion or clean-baseline attestation is reported.
