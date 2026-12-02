---
type: "source"
kind: "paper"
title: "The Lazarus Effect: Healing Compromised Devices in the Internet of Small Things"
author: ["Huber, Manuel","Hristozov, Stefan","Ott, Simon","Sarafov, Vasil","Peinado, Marcus"]
issued: "2020-10-05"
publisher: "Proceedings of the 15th ACM Asia Conference on Computer and Communications Security"
container-title: "Proceedings of the 15th ACM Asia Conference on Computer and Communications Security"
doi: "10.1145/3320269.3384723"
arxiv: "2005.09714v1"
link: "https://doi.org/10.1145/3320269.3384723"
edition: "Author preprint v1; ASIA CCS 2020 proceedings identity"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://arxiv.org/html/2005.09714v1"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
---

# The Lazarus Effect: Healing Compromised Devices in the Internet of Small Things

**Provenance.** Imported from Escher’s dot draft (Lazarus - Forced Reset and Conditional Firmware Recovery.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2005.09714v1); remaining draft material was retained under the two-fact import rule, without independent replication. Bibliography verifies the proceedings identity; the read edition is arXiv v1 dated 2020-05-19.

## Who is behind it

Fraunhofer AISEC/Microsoft Research developers evaluate their own system.

## Facts

- TrustZone-M mediates flash, power and watchdog access; withholding signed tickets "will force a device reset" despite OS resistance (§§5,7). As of 2026-10-15; original source account/analysis. ^f1
- A 100-run boot experiment averaged 15.720 seconds from trusted-loader entry to first execution after installing a "58 KB update" (§6, Table 3), excluding detection and reset-trigger delay. As of 2026-10-15; original source account/analysis. ^f2
- ESP8266 firmware is assumed "not subject to compromise"; its acknowledged corruption risk can sever networking (§5, Update Downloader). As of 2026-10-15; original source account/analysis. ^f3

## Views

Authors claim bounded recoverability (§7). The implementation supports reset authority below an untrusted OS, conditional on protected peripherals and a usable recovery channel, not recovery from administrator/hub compromise. ^v1

## Summary

Lazarus places reset authority and recovery logic below an untrusted embedded operating system, using a protected watchdog mechanism and hub-signed tickets. A small-device prototype shows firmware replacement after reset, conditional on the trusted core, protected peripherals, external hub and usable recovery channel; it does not measure detection time or adversarial worst-case restoration.

## Key numbers

100 timing runs; 58 KB update; 15.720 s mean patched boot from loader entry (§6, Table 3; f2).

## Methods and limits

Cortex-M33/FreeRTOS prototype; trusted core, hub, provisioning and functioning hardware assumed. Network blocking must end; repeated downloader compromise requires outside intervention. Detection and physical attacks are excluded (§§3,4.5,7). Timing does not establish adversarial worst-case recovery.
