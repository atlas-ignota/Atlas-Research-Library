---
type: topic
title: "Industrial remote access and isolation boundaries"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Industrial remote access and isolation boundaries

**Scope.** Vendor access sessions, physical disconnection, unattended links, private cellular/APN connectivity and gateway exposure in industrial systems. Requirements and carrier offers describe intended controls, without establishing deployed isolation or process-safety independence. [[Exposed industrial devices and owner notification]] covers scans and owner notification; [[Industrial safety-system compromise, bypasses and independence]] covers protective-system compromise.

**Read this first.** This topic organizes existing library source notes. Their dates, editions, reading limits and attributed uncertainty apply; this organizer did not reopen the original publications or perform a new primary-source audit.

## Overview

- **Local physical control.** ASD's October 2021 remote-access guidance specifies physical disconnection outside approved sessions, preferably cable removal, or a key-operated switch near local operators. This is a designed access-control measure, without measured attack-isolation latency. [ASD 2021 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ACSC%20industrial%20control%20systems%20-%20Remote%20access%20protocol.md)

- **Unattended connections are in scope.** NERC CIP-005-7 requires methods to identify and disable active vendor access, explicitly including system-to-system remote access for applicable assets. This is normative coverage of unattended connections, without measured containment performance or a uniquely required physical implementation. [NERC CIP-005-7 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/CIP-005-7%20-%20Interactive%20and%20system-to-system%20vendor%20remote%20access.md)

- **Private APN is not a complete boundary.** AT&T's February 2017 dedicated-APN attachment explicitly requires Internet connectivity for the described service. It also permits several public/private addressing options, so the contractual condition does not establish that every attached device is publicly reachable. [AT&T 2017 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ATT%20Private%20Mobile%20Connection%20-%20Dedicated%20APN%20attachment%202017.md)

## Facts

### Vendor access and local disconnection

- ASD's October 2021 remote-access guidance specifies physical disconnection outside approved sessions, preferably cable removal, or a key-operated switch near local operators. This is a designed access-control measure, without measured attack-isolation latency. [ASD 2021 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ACSC%20industrial%20control%20systems%20-%20Remote%20access%20protocol.md)
- NERC CIP-005-7 requires methods to identify and disable active vendor access, explicitly including system-to-system remote access for applicable assets. This is normative coverage of unattended connections, without measured containment performance or a uniquely required physical implementation. [NERC CIP-005-7 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/CIP-005-7%20-%20Interactive%20and%20system-to-system%20vendor%20remote%20access.md)

- The wind-cybersecurity roadmap separates local autonomous response from centrally controlled plant setpoints and curtailment; it is an architecture description rather than a maker-specific permissions audit. [Wind roadmap f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DOE%20Roadmap%20for%20Wind%20Cybersecurity%202020%20-%20Vendor%20access%20and%20layered%20control.md)
- Woodward says the Flex500 family is not a cybersecure product and cannot itself verify firmware integrity; external checks are required. [Woodward 2026 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Flex500%20Digital%20Control%20Security%20Manual%20-%20Woodward%202026.md)
- CELSE's 2016 O&M contract grants direct DCS interfacing and operational-data access through dedicated, Internet or telephone connections; this documents contractual access authority. [CELSE GE agreement f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GE%20CELSE%20O%20and%20M%20agreement%202016%20-%20Direct%20DCS%20data%20access.md)
- GE's M&D page claims coverage of more than one thousand plants, which neither counts turbines nor establishes writable endpoints. [GE M&D page f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GE%20Vernova%20gas%20M%20and%20D%20-%20Fleet%20reach%20and%20remote%20combustion%20tuning.md)
- GE's Visor read-only configuration uses hardware/software restrictions for monitoring only; the variant's stated access boundary must be retained. [GE Visor page f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GE%20Vernova%20Visor%20-%20Remote%20read%20and%20write%20access%20modes.md)
- MHI reports 291 units connected to monitoring/support in April 2025 across several generation/storage types, a broader denominator than its earlier thermal-unit count. [MHI 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/MHI%20Sustainability%20Databook%202025%20-%20TOMONI%20real-time%20connections.md)
- TOMONI's vendor account counts 138 cloud-connected thermal units at end-May 2023; this is not a count of remote-tuning installations. [TOMONI 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/MHI%20TOMONI%202023%20-%20Connected%20units%20and%20remote%20combustion%20parameter%20changes.md)
- NCSC calls network isolation an extreme option when robust data-flow controls are absent; its January 2026 guide is advice rather than an isolation order. [NCSC CNI guide f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/NCSC%20severe%20cyber%20threat%20-%20CNI%20isolation%20and%20islanding%202026.md)
- NSA/CISA recommend disconnecting unnecessary Internet links and otherwise using compensating controls; the guidance does not document an actual utility shutdown. [NSA CISA 2020 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/NSA%20CISA%202020%20-%20Immediate%20OT%20exposure%20reduction%20and%20manual%20resilience.md)
- Emerson describes dedicated excitation logic connected through interface cards to the Ovation network and additional standard-controller functions; dedication alone does not establish isolation. [Emerson excitation f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Ovation%20Excitation%20Control%20Architecture%20-%20Emerson.md)
- Siemens' GenAdvisor offering transfers trend/alarm data by VPN for remote evaluation, a described data path rather than evidence of remote actuation. [Siemens monitoring f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Siemens%20Energy%20GenAdvisor%20-%20Generator%20data%20sent%20to%20Power%20Diagnostics%20Center.md)
- Siemens' system-expert service offers administration, diagnosis, maintenance and engineering connections to customer I&C/electrical systems. [Siemens expert services f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Siemens%20Energy%20Remote%20Expert%20Centers%20-%20DCS%20service%20reach.md)
- The remote-operations-centre FAQ offers plant output adjustment in response to trading signals, documenting a broader advertised authority than monitoring. [Remote Operations Centers f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Siemens%20Energy%20remote%20operations%20-%20Plant%20dispatch%20and%20control.md)
- Vestas' July 2020 ROC brochure includes remote resets among basic services. [Vestas ROC f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Vestas%20ROC%202020%20-%20Remote%20resets%20software%20uploads%20and%20voltage%20setpoints.md)
- The Madison Gas and Electric/Vestas supply agreement requires unrestricted local and remote access during the covered service period to support availability covenants. This is a contractual access condition. [Vestas agreement f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Vestas%20Top%20of%20Iowa%202006%20agreement%20-%20Required%20remote%20access%20and%20turbine%20group%20commands.md)
- Siemens' electrical-services portfolio includes expert parameter adjustment during remote protection/excitation-system inspections. [Siemens electrical services f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Siemens%20Energy%20electrical%20services%202022%20-%20Remote%20protection%20parameter%20adjustments.md)

- Siemens Energy Austria's December 2024 standard terms expressly include remote installation of updates, fixes and patches and require customer-provided Internet access. Customer activation/acceptance of each session applies only if separately agreed; these terms do not establish universal per-session operator consent. [Siemens Energy Austria 2024 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Siemens%20Energy%20Austria%20service%20terms%202024%20-%20Required%20access%20and%20conditional%20session%20approval.md)

- Phaidra describes Prism as read-only and its cooling agent as able to act within defined permissions. Its single outbound TLS connection and no-persistent-remote-access claims concern connection design, without showing that an established session cannot carry commands or independently validating each site's permissions. [Phaidra accessed 2026 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Phaidra%20security%20-%20Read-only%20Prism%20and%20permissioned%20control%20agents.md)

### Gateway exposure and observation limits

- Flare reports Sierra Wireless ACEmanager on 968 and Cradlepoint on 535 of 4,131 Rockwell-identity hosts in its July–August 2026 collection. These are gateway fingerprints within a PLC-selected scan-index population, without established firmware, credentials or exploitation. [Cheek 2026 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/After%20Minnesota%20water%20attacks%20-%20Counting%20exposed%20Rockwell%20PLCs.md)

- OTORIO's vendor-row counts are historical Shodan-filter results, with no specified scan date; they do not establish current exposed devices, confirmed flaws or victims. [OTORIO 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Industrial%20Wireless%20IoT%20-%20The%20direct%20path%20to%20your%20Level%200.md)
- Forescout's Sierra: 21 reports 86,174 internet-exposed ACEmanager instances, including 68,605 in the US, in its dated scan. These are interface observations rather than confirmed compromised plants. [Sierra: 21 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/SIERRA21%20-%20Living%20on%20the%20Edge.md)

### Private cellular and carrier connectivity

- AT&T's current Private Mobile Connection page offers enterprise segmentation alongside combinations of VPN and Internet routes. The carrier specification documents configurable connectivity; a private-APN product name alone does not establish a deployed isolation boundary. [AT&T accessed 2026 f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ATT%20Private%20Mobile%20Connection%20-%20Carrier%20network%20options.md)
- AT&T's February 2017 dedicated-APN attachment explicitly requires Internet connectivity for the described service. It also permits several public/private addressing options, so the contractual condition does not establish that every attached device is publicly reachable. [AT&T 2017 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ATT%20Private%20Mobile%20Connection%20-%20Dedicated%20APN%20attachment%202017.md)
- INCD's APN guidance catalogues carrier-management compromise and insufficient endpoint separation as threat scenarios; it recommends blocking internet access and applying end-to-end encryption regardless of private APN infrastructure. Guidance does not measure carrier deployment. [INCD f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Securing%20Access%20Point%20Name%20APN%20Infrastructure.md)
- Verizon's private-network offering promises segregated networking and customer-authorized subscribers; the product statement alone does not verify isolation at any installed site. [Verizon Private Network f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Verizon%20Wireless%20Private%20Network%20-%20Carrier%20isolation%20and%20connection%20options.md)

## Views

## Contradictions

## Key numbers

## Open questions

No directly matching existing Q-note was identified for this intake; the neighboring topics in Scope provide current routes.

## Gaps

No fleet-wide implementation audit, verified session-disconnection latency or representative comparison of private cellular configurations and physical isolation outcomes is held.

## Sources

- [Industrial control systems: Remote access protocol](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ACSC%20industrial%20control%20systems%20-%20Remote%20access%20protocol.md) · tier 1 · report · 2017
- [Flex500 Digital Control: Security Manual](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Flex500%20Digital%20Control%20Security%20Manual%20-%20Woodward%202026.md) · tier 1 · report · 2026
- [Industrial Wireless IoT - The direct path to your Level 0](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Industrial%20Wireless%20IoT%20-%20The%20direct%20path%20to%20your%20Level%200.md) · tier 1 · report · 2023
- [How to prepare for and plan your organisation's response to severe cyber threat: a guide for CNI](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/NCSC%20severe%20cyber%20threat%20-%20CNI%20isolation%20and%20islanding%202026.md) · tier 1 · report · 2026
- [NSA and CISA Recommend Immediate Actions to Reduce Exposure Across all Operational Technologies and Control Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/NSA%20CISA%202020%20-%20Immediate%20OT%20exposure%20reduction%20and%20manual%20resilience.md) · tier 1 · report · 2020
- [Securing Access Point Name (APN) Infrastructure](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Securing%20Access%20Point%20Name%20APN%20Infrastructure.md) · tier 1 · report · 2025
- [Sierra:21 — Living on the Edge: Supply Chain Vulnerabilities in OT/IoT Routers](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/SIERRA21%20-%20Living%20on%20the%20Edge.md) · tier 1 · report · 2023
- [After the Minnesota Water System Cyberattacks: Why Every Count of Exposed Rockwell PLCs Differs](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/After%20Minnesota%20water%20attacks%20-%20Counting%20exposed%20Rockwell%20PLCs.md) · tier 2 · post · 2026
- [AT&T Private Mobile Connection](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ATT%20Private%20Mobile%20Connection%20-%20Carrier%20network%20options.md) · tier 2 · webpage · undated
- [CIP-005-7 — Cyber Security — Electronic Security Perimeter(s)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/CIP-005-7%20-%20Interactive%20and%20system-to-system%20vendor%20remote%20access.md) · tier 2 · standard · undated
- [Private Mobile Connection (formerly Commercial Connectivity Services (CCS)) – Dedicated APN Attachment](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ATT%20Private%20Mobile%20Connection%20-%20Dedicated%20APN%20attachment%202017.md) · tier 2 · report · 2017
- [Roadmap for Wind Cybersecurity](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DOE%20Roadmap%20for%20Wind%20Cybersecurity%202020%20-%20Vendor%20access%20and%20layered%20control.md) · tier 2 · report · 2020
- [Operation & Maintenance Agreement between CELSE and GE entities, dated December 22, 2016](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GE%20CELSE%20O%20and%20M%20agreement%202016%20-%20Direct%20DCS%20data%20access.md) · tier 2 · report · 2016
- [Streamline operations with GE Vernova's Monitoring and Diagnostic (M&D) Services](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GE%20Vernova%20gas%20M%20and%20D%20-%20Fleet%20reach%20and%20remote%20combustion%20tuning.md) · tier 2 · webpage
- [Visor](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GE%20Vernova%20Visor%20-%20Remote%20read%20and%20write%20access%20modes.md) · tier 2 · webpage
- [Mitsubishi Heavy Industries Group Sustainability Databook 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/MHI%20Sustainability%20Databook%202025%20-%20TOMONI%20real-time%20connections.md) · tier 3 · report · 2025
- [The Latest Initiative of Intelligent Solution TOMONI® to Achieve Carbon Neutrality](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/MHI%20TOMONI%202023%20-%20Connected%20units%20and%20remote%20combustion%20parameter%20changes.md) · tier 2 · report · 2023
- [Excitation Control System](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Ovation%20Excitation%20Control%20Architecture%20-%20Emerson.md) · tier 3 · webpage
- [SE GS C CD Electrical Services — Service Portfolio Overview](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Siemens%20Energy%20electrical%20services%202022%20-%20Remote%20protection%20parameter%20adjustments.md) · tier 2 · report · 2022
- [On-line Monitoring, Diagnostics & Predictive Maintenance](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Siemens%20Energy%20GenAdvisor%20-%20Generator%20data%20sent%20to%20Power%20Diagnostics%20Center.md) · tier 3 · webpage
- [System expert services for power generation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Siemens%20Energy%20Remote%20Expert%20Centers%20-%20DCS%20service%20reach.md) · tier 2 · webpage
- [Remote Operations Centers for power plants](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Siemens%20Energy%20remote%20operations%20-%20Plant%20dispatch%20and%20control.md) · tier 2 · webpage
- [Verizon Wireless Private Network](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Verizon%20Wireless%20Private%20Network%20-%20Carrier%20isolation%20and%20connection%20options.md) · tier 2 · webpage
- [Vestas Remote Operations Centre (ROC) — World-class monitoring and controlling services for optimal wind park operation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Vestas%20ROC%202020%20-%20Remote%20resets%20software%20uploads%20and%20voltage%20setpoints.md) · tier 2 · report · 2020
- [Wind Turbine Supply Agreement — Madison Gas and Electric / Vestas-American, Top of Iowa Phase III, with SCADA Exhibit D.2.1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Vestas%20Top%20of%20Iowa%202006%20agreement%20-%20Required%20remote%20access%20and%20turbine%20group%20commands.md) · tier 2 · report · 2006
- [Security for mission-critical infrastructure](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Phaidra%20security%20-%20Read-only%20Prism%20and%20permissioned%20control%20agents.md) · tier 3 · webpage
- [International Terms and Conditions for Service Business — Siemens Energy Austria GmbH, Version 12/2024](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Siemens%20Energy%20Austria%20service%20terms%202024%20-%20Required%20access%20and%20conditional%20session%20approval.md) · tier 2 · report · 2024
