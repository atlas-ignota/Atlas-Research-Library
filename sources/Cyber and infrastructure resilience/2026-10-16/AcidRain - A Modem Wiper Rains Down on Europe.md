---
type: source
kind: "report"
title: "AcidRain | A Modem Wiper Rains Down on Europe"
author: ["Guerrero-Saade, Juan Andrés","van Amerongen, Max"]
issued: "2022-03-31"
publisher: "SentinelLABS / SentinelOne"
link: "https://www.sentinelone.com/labs/acidrain-a-modem-wiper-rains-down-on-europe/"
tier: 2
accessed: 2026-10-16
areas: ["Cyber and infrastructure resilience"]
topics: ["Recovery of damaged field devices"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AcidRain | A Modem Wiper Rains Down on Europe

**Provenance.** Original malware analysis, found through Viasat references; read complete article and helper extraction. HTML metadata dates original publication March 31, 2022 and modification January 9, 2025. The article preserves its initial hypothesis and subsequent Viasat response.

**Who is behind it.** Named SentinelLABS malware researchers at a security vendor. Original binary analysis; operator confirmation is quoted through journalists, not independently obtained operational records.

## Facts

- The analyzed payload is “ELF MIPS malware designed to wipe modems and routers” (Executive summary). As of March 2022; original analysis. ^f1
- It erases or overwrites storage-device data, commits writes, then the “device is rebooted” (Technical overview). Original analysis; rendered-inoperable operation does not demonstrate damaged electronics. ^f2
- The authors describe affected modems as “in need of reflashing or replacing” (The Viasat Explanation). Viasat's subsequently quoted statement identifies the analyzed binary as consistent with its incident account; that confirmation is repeated from journalism. ^f3

## Views

- Guerrero-Saade and van Amerongen give medium confidence to developmental similarities with VPNFilter's destructive component; they explicitly withhold a conclusive code-lineage attribution (Conclusions). ^v1

## Summary

AcidRain offers a plausible mechanism for unbootable satellite terminals: widespread storage erasure followed by restart. The updated article separates this executable from compromise of standard firmware distribution. Its technical evidence supports software-induced failure, while Viasat's note supplies the operator's recovery account.

## Key numbers

- No repair-throughput or completed-replacement count is measured here.

## Methods and limits

Malware reverse engineering, not an installed-fleet recovery study. No measured remote-reflash success rate, site-visit duration, restoration distribution or payer. Do not interpret the initial supply-chain hypothesis as a verified finding.
