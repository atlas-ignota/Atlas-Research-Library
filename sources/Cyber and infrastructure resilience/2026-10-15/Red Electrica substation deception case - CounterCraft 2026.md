---
type: source
kind: post
title: "Network Deception for Energy and Utilities: Detecting Substation and Grid Reconnaissance Early"
author: ["CounterCraft"]
issued: 2026-07-02
publisher: "CounterCraft"
link: "https://www.countercraftsec.com/blog/network-deception-energy-utilities/"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Utility deception deployments and operating capacity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Network Deception for Energy and Utilities: Detecting Substation and Grid Reconnaissance Early

**Provenance.** Vendor's public retelling of its named Red Eléctrica deployment; read the case subsection. HTML metadata supplies issue date. Earlier [July 2023 case introduction](https://www.countercraftsec.com/blog/ics-security-a-case-study-with-red-electrica/) was also read; the detailed downloadable case requires a form and was not obtained. These describe the same case, not independent replications.

**Who is behind it.** CounterCraft sells the platform. A named customer and contract improve adoption evidence, but the vendor selects and interprets the outcome. No customer incident telemetry is released here.

## Facts

- The case used "a physical communication rack that mimicked a real electrical substation" (Red Eléctrica subsection). Original vendor account, retold July 2026; deployment date unspecified. ^f1
- A high-priority alert arrived "less than two weeks later" (same subsection), reporting VPN exploitation of CVE-2018-13382 and reconnaissance behind the VPN. Six hours separated the first exploit and second VPN connection. Original vendor account; no real substation breach established. ^f2

## Views

- CounterCraft interprets the six-hour gap before a second VPN connection as evidence beyond basic automation. Timing alone cannot independently establish a human rather than scripted or AI-assisted operator; confidence is unquantified. ^v1

## Summary

Automated VNC, telnet and portal attempts appeared quickly. The more consequential engagement exercised an emulated substation access path. [[Red Electrica 2021 annual accounts - cyber deception pilot]] independently anchors a pilot in 2021; it does not prove this exact capture date or continuous deployment through 2026.

## Key numbers

- <2 weeks to the reported exploitation alert; six hours between exploit and later VPN connection: case subsection.
- No deployment price or total operating duration disclosed.

## Methods and limits

This is an internet-facing decoy experiment beside real operations. No comparison network, missed-attack denominator, measured operator response or AI-agent classifier is published. Do not turn a newly published retelling into evidence of a currently active fleet.
