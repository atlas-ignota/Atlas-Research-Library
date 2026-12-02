---
type: topic
title: "Datacentre power and cooling management vulnerabilities"
areas: ["AI infrastructure security"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Datacentre power and cooling management vulnerabilities

**Scope.** Networked UPS, PDU, cooling and datacentre management paths: affected products/configurations, laboratory effects, remedies and exposed-device populations. [[Model-weight and datacentre security engineering]] covers integrated facility protection; [[Exposed industrial devices and owner notification]] covers discovery and notification.

**Read this first.** This note organizes the linked library readings; it does not repeat their primary-source checks. Measurements, proposals, provider claims and legal instruments retain the dates and limits stated in those readings.

## Overview

- **Product-specific management paths.** Schneider's notification includes cooling products using affected NMC2 software and identifies corrected versions. Product-specific rows and interaction prerequisites qualify any inference from shared-component exposure to unauthenticated facility takeover. [APC Network Management Cards and embedded devices - Schneider 2022 f2](../sources/AI%20infrastructure%20security/2026-10-17/APC%20Network%20Management%20Cards%20and%20embedded%20devices%20-%20Schneider%202022.md).
- **PDU execution exposure.** CISA says Dataprobe iBoot-PDU vulnerabilities could permit unauthenticated remote execution on a power controller. The advisory identifies a possible management path, rather than an observed shutdown or exploitation prevalence. [Dataprobe iBoot-PDU - CISA ICSA-22-263-03 f1](../sources/AI%20infrastructure%20security/2026-10-17/Dataprobe%20iBoot-PDU%20-%20CISA%20ICSA-22-263-03.md).
- **Disabled-by-default interface.** CISA describes unauthenticated remote execution in Schneider management software when an HTTP interface disabled by default is enabled. The advisory identifies affected configurations and fixes, without establishing deployment of that exposed path. [EcoStruxure IT Data Center Expert - CISA July 2025 f2](../sources/AI%20infrastructure%20security/2026-10-17/EcoStruxure%20IT%20Data%20Center%20Expert%20-%20CISA%20July%202025.md).
- **Mixed exposed-device population.** Censys counted 2,617 active IPv4 networked power switches using rudimentary signatures in July 2021. The mixed professional/consumer population does not count datacentres, establish exploitability or confirm vulnerable PDUs. [Exposed Outlets - Censys power-switch census f1](../sources/AI%20infrastructure%20security/2026-10-17/Exposed%20Outlets%20-%20Censys%20power-switch%20census.md).
- **Observed UPS access** CISA and DOE's March 2022 warning reports actual threat-actor access to internet-connected UPS devices, often through unchanged default credentials, with ownership spread across IT, building operations and contractors; it provides no victim count, verified outage or link to a specific exploit family. [Cybersecurity and Infrastructure Security Agency 2022 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Mitigating%20Attacks%20Against%20Uninterruptible%20Power%20Supply%20Devices.md).
- **Laboratory physical damage** Armis demonstrates malicious firmware installation and physical damage to laboratory APC UPS units under a man-in-the-middle prerequisite; abnormal output and a destroyed UPS do not establish destruction of connected servers or a production-datacentre attack. [Levy 2022 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/TLStorm%20-%20APC%20Smart-UPS%20vulnerability%20research.md).

## Facts

### Affected management paths and configurations

- Schneider's notification includes cooling products using affected NMC2 software and identifies corrected versions. Product-specific rows and interaction prerequisites qualify any inference from shared-component exposure to unauthenticated facility takeover. [APC Network Management Cards and embedded devices - Schneider 2022 f2](../sources/AI%20infrastructure%20security/2026-10-17/APC%20Network%20Management%20Cards%20and%20embedded%20devices%20-%20Schneider%202022.md).
- CISA says Dataprobe iBoot-PDU vulnerabilities could permit unauthenticated remote execution on a power controller. The advisory identifies a possible management path, rather than an observed shutdown or exploitation prevalence. [Dataprobe iBoot-PDU - CISA ICSA-22-263-03 f1](../sources/AI%20infrastructure%20security/2026-10-17/Dataprobe%20iBoot-PDU%20-%20CISA%20ICSA-22-263-03.md).
- CISA describes unauthenticated remote execution in Schneider management software when an HTTP interface disabled by default is enabled. The advisory identifies affected configurations and fixes, without establishing deployment of that exposed path. [EcoStruxure IT Data Center Expert - CISA July 2025 f2](../sources/AI%20infrastructure%20security/2026-10-17/EcoStruxure%20IT%20Data%20Center%20Expert%20-%20CISA%20July%202025.md).

- Team82 demonstrates an iBoot-PDU cloud authorization flaw enabling remote outlet control through a valid cloud session even behind NAT; its 2022 disclosure establishes a management-path attack chain, without an operating-datacentre incident, hardware-damage result or all-customer exploitation. [Katz 2022 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/Jumping%20NAT%20to%20Shut%20Down%20Electric%20Devices.md).
- CISA and DOE's March 2022 warning reports actual threat-actor access to internet-connected UPS devices, often through unchanged default credentials, with ownership spread across IT, building operations and contractors; it provides no victim count, verified outage or link to a specific exploit family. [Cybersecurity and Infrastructure Security Agency 2022 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Mitigating%20Attacks%20Against%20Uninterruptible%20Power%20Supply%20Devices.md).
- Trellix reports vulnerabilities and available fixes in CyberPower management software and Dataprobe PDUs, including authentication bypass and code execution; the report found no known malicious use and presents prolonged outages and broader damage as scenarios. [Chick 2023 f1, f2, f3, f4, v1](../sources/AI%20infrastructure%20security/2026-10-17/The%20Threat%20Lurking%20in%20Data%20Centers%20-%20Trellix%202023.md).
- CISA's Trane advisory lists product-specific affected versions and distinct per-vulnerability remedies, with no known public exploitation reported; its brief root-access account omits the original research's enabled-SSH prerequisite and does not establish facility outage probability. [Cybersecurity and Infrastructure Security Agency 2026 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Trane%20Tracer%20controllers%20-%20CISA%20ICSA-26-071-01.md).
- Team82's Trane experiments distinguish root access requiring manually enabled SSH from a separate unauthenticated server DoS and information disclosure; internally inconsistent version descriptions and unmeasured downstream effects require product-specific remediation and facility-impact caveats. [Zaltzman 2026 f1, f2, f3, f4, f5](../sources/AI%20infrastructure%20security/2026-10-17/Turning%20Up%20the%20Heat%20-%20Hacking%20Trane%20HVAC%20Controllers.md).

- CISA's May 2025 Vertiv advisory describes protected-function bypass and a stack overflow capable of denial of service or remote execution on affected control cards; it does not demonstrate physical damage. [Vertiv Liebert RDU101 and UNITY f2](../sources/AI%20infrastructure%20security/2026-10-17/Vertiv%20Liebert%20RDU101%20and%20UNITY%20-%20CISA%202025.md)

### Laboratory effects and exposed-device populations

- Team82 reports changing a UPS card password, obtaining its web interface and shutting off connected lab devices. Unspecified load and standalone-card conditions do not demonstrate a production datacentre outage or destruction. [Attacking UPS Network Cards to Take Down Data Centers f3](../sources/AI%20infrastructure%20security/2026-10-17/Attacking%20UPS%20Network%20Cards%20to%20Take%20Down%20Data%20Centers.md).
- Censys counted 2,617 active IPv4 networked power switches using rudimentary signatures in July 2021. The mixed professional/consumer population does not count datacentres, establish exploitability or confirm vulnerable PDUs. [Exposed Outlets - Censys power-switch census f1](../sources/AI%20infrastructure%20security/2026-10-17/Exposed%20Outlets%20-%20Censys%20power-switch%20census.md).

- ICS-CERT confirmed unauthorized temperature-setpoint changes in a state-government building's internet-accessible energy-management system in January 2012; staff restored settings and removed internet access, while the report describes no datacentre outage, destroyed equipment or permanent damage. [Industrial Control Systems Cyber Emergency Response Team 2012 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/ICS-CERT%20Monthly%20Monitor%20February%202012%20-%20HVAC%20setpoint%20intrusion.md).
- Claroty's July 2026 vendor cohort distinguishes directly internet-exposed facility assets from assets reachable after an internal foothold; one-hop adjacency and known-exploited-vulnerability presence measure potential exposure rather than observed compromise or confirmed facility effects. [Claroty Team82 2026 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/State%20of%20CPS%20Security%20-%20Data%20Center%20Exposures.md).
- Armis demonstrates malicious firmware installation and physical damage to laboratory APC UPS units under a man-in-the-middle prerequisite; abnormal output and a destroyed UPS do not establish destruction of connected servers or a production-datacentre attack. [Levy 2022 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/TLStorm%20-%20APC%20Smart-UPS%20vulnerability%20research.md).

## Views

## Contradictions

## Key numbers

- Censys counted 2,617 active IPv4 power switches in July 2021; this is a mixed-device population rather than a datacentre count. [Exposed Outlets - Censys power-switch census f1](../sources/AI%20infrastructure%20security/2026-10-17/Exposed%20Outlets%20-%20Censys%20power-switch%20census.md).

## Open questions

None linked.

## Gaps

Installed vulnerable-facility counts, production attack outcomes, independently verified patch coverage and recoverability of every controlled load remain missing.

## Sources

- [Critical vulnerabilities in a TLS library lead to complete pwnage of a popular Cloud-connected UPS](../sources/AI%20infrastructure%20security/2026-10-17/TLStorm%20-%20APC%20Smart-UPS%20vulnerability%20research.md) · tier 1 · "report" · 2022
- [Exposed Outlets: Don’t Let Attackers Turn You Off](../sources/AI%20infrastructure%20security/2026-10-17/Exposed%20Outlets%20-%20Censys%20power-switch%20census.md) · tier 1 · "post" · 2021
- [Jumping NAT to Shut Down Electric Devices](../sources/AI%20infrastructure%20security/2026-10-17/Jumping%20NAT%20to%20Shut%20Down%20Electric%20Devices.md) · tier 1 · "post" · 2022
- [Mitigating Attacks Against Uninterruptible Power Supply Devices](../sources/AI%20infrastructure%20security/2026-10-17/Mitigating%20Attacks%20Against%20Uninterruptible%20Power%20Supply%20Devices.md) · tier 1 · "report" · 2022
- [State of CPS Security: Data Center Exposures](../sources/AI%20infrastructure%20security/2026-10-17/State%20of%20CPS%20Security%20-%20Data%20Center%20Exposures.md) · tier 1 · "report" · 2026
- [Turning Up the Heat: Hacking Trane HVAC Controllers](../sources/AI%20infrastructure%20security/2026-10-17/Turning%20Up%20the%20Heat%20-%20Hacking%20Trane%20HVAC%20Controllers.md) · tier 1 · "post" · 2026
- [Attacking UPS Network Cards to Take Down Data Centers](../sources/AI%20infrastructure%20security/2026-10-17/Attacking%20UPS%20Network%20Cards%20to%20Take%20Down%20Data%20Centers.md) · tier 2 · "post" · 2026
- [ICS-CERT Monthly Monitor — February 2012](../sources/AI%20infrastructure%20security/2026-10-17/ICS-CERT%20Monthly%20Monitor%20February%202012%20-%20HVAC%20setpoint%20intrusion.md) · tier 2 · "report" · 2012
- [Schneider Electric EcoStruxture IT Data Center Expert](../sources/AI%20infrastructure%20security/2026-10-17/EcoStruxure%20IT%20Data%20Center%20Expert%20-%20CISA%20July%202025.md) · tier 2 · "article" · 2025
- [The Threat Lurking in Data Centers – Hack Power Management Systems, Take All the Power](../sources/AI%20infrastructure%20security/2026-10-17/The%20Threat%20Lurking%20in%20Data%20Centers%20-%20Trellix%202023.md) · tier 2 · "post" · 2023
- [APC by Schneider Electric Network Management Cards (NMC) and NMC Embedded Devices](../sources/AI%20infrastructure%20security/2026-10-17/APC%20Network%20Management%20Cards%20and%20embedded%20devices%20-%20Schneider%202022.md) · tier 3 · "report" · 2021
- [Dataprobe iBoot-PDU (Update A)](../sources/AI%20infrastructure%20security/2026-10-17/Dataprobe%20iBoot-PDU%20-%20CISA%20ICSA-22-263-03.md) · tier 3 · "article" · 2022
- [Trane Tracer SC, Tracer SC+, and Tracer Concierge](../sources/AI%20infrastructure%20security/2026-10-17/Trane%20Tracer%20controllers%20-%20CISA%20ICSA-26-071-01.md) · tier 3 · "article" · 2026
- [Vertiv Liebert RDU101 and UNITY](../sources/AI%20infrastructure%20security/2026-10-17/Vertiv%20Liebert%20RDU101%20and%20UNITY%20-%20CISA%202025.md) · tier 3 · "article" · 2025
