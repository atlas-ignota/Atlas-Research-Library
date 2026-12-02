---
type: topic
title: "Residential proxy networks and measurement limits"
areas: ["AI infrastructure security"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Residential proxy networks and measurement limits

**Scope.** Residential proxy populations, address attribution, traffic classification, criminal charging claims and observations of control or replacement after disruption. [[Botnet and malware takedowns]] covers intervention mechanisms; [[Durability and rebound after botnet takedowns]] covers broader post-intervention outcomes; [[Infrastructure attribution, contacts and physical dependencies]] covers operator contact and service mapping.

## Overview

- **Population units.** Chiapponi and colleagues observed 13,897 unique IP addresses in one selected scraping campaign and modeled a campaign-accessible pool below 70,000; they explicitly restrict the result to that campaign, rather than a provider's inventory or concurrent devices. [Chiapponi 2021 f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/Botnet%20Sizes%20-%20When%20Maths%20Meet%20Myths.md).
- **Disruption endpoint.** GTIG's January 2026 IPIDEA investigation links shared proxy brands and SDKs to common infrastructure and describes domain-resolution disruption; its estimated reduction of available devices is distinct from control-server counts and does not prove complete cleanup or permanent service destruction. [Google Threat Intelligence Group 2026 f2, f3, f5, v1](../sources/AI%20infrastructure%20security/2026-10-17/IPIDEA%20disruption%20-%20Google%20Threat%20Intelligence%20January%202026.md).
- **Measurement access.** Santos traces an IPIDEA telemetry blackout to exhausted research accounts and unavailable top-ups, followed by recovered collection near prior scale; loss of measurement access did not establish that residential relay execution had ceased. [Santos 2026 f4, f5](../sources/AI%20infrastructure%20security/2026-10-17/Residential%20proxy%20and%20malware%20ecosystems%20-%20Bitsight%202026.md).
- **Charging claims.** The YunHe Wang indictment separately alleges a cumulative 911 S5 address inventory and rotating access offered at a time, while asserting continuing device compromise after service closure; these charging claims do not independently measure concurrent working exits. [U.S. Department of Justice 2023 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/United%20States%20v%20YunHe%20Wang%20-%20911%20S5%20indictment.md).

## Facts

### Population and attribution limits

- Chiapponi and colleagues observed 13,897 unique IP addresses in one selected scraping campaign and modeled a campaign-accessible pool below 70,000; they explicitly restrict the result to that campaign, rather than a provider's inventory or concurrent devices. [Chiapponi 2021 f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/Botnet%20Sizes%20-%20When%20Maths%20Meet%20Myths.md).
- Mi and colleagues observe millions of cumulative residential-proxy addresses across five purchased services, with inconsistent collection-window descriptions; the counts measure addresses encountered over time rather than unique devices or simultaneously usable exits. [Mi 2019 f1](../sources/AI%20infrastructure%20security/2026-10-17/Resident%20Evil%20-%20Understanding%20Residential%20IP%20Proxy%20as%20a%20Dark%20Service.md).
- The YunHe Wang indictment separately alleges a cumulative 911 S5 address inventory and rotating access offered at a time, while asserting continuing device compromise after service closure; these charging claims do not independently measure concurrent working exits. [U.S. Department of Justice 2023 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/United%20States%20v%20YunHe%20Wang%20-%20911%20S5%20indictment.md).

- The mobile-proxy study observed 8,188,438 distinct IP addresses across nine services and 42 million successful probes in provider-specific April–August 2019 windows; addresses are cumulative observations, not concurrent devices. [Your Phone is My Proxy: Detecting and Understanding Mobile Proxy Networks f1](../sources/AI%20infrastructure%20security/2026-10-17/Your%20Phone%20is%20My%20Proxy%20-%20Mobile%20Proxy%20Networks.md)

### Traffic classification and evasion

- The residential-proxy traffic study separately measures sampled exit addresses and controlled-node flows, and records failed Honeygain purchaser onboarding despite supply-node enrollment; its cumulative addresses and traffic volumes do not establish simultaneous device capacity. [Huang 2024 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Shining%20Light%20into%20the%20Tunnel%20-%20Residential%20Proxy%20Traffic.md).

### Control, replacement and disruption

- The FBI-led 911 S5 advisory dates administrator closure to July 2022 and Cloudrouter rebranding to October 2023; this relaunch chronology predates the May 2024 enforcement action and therefore cannot measure recovery after that takedown. [Federal Bureau of Investigation 2024 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Guidance%20on%20the%20911%20S5%20Residential%20Proxy%20Service.md).
- GTIG's January 2026 IPIDEA investigation links shared proxy brands and SDKs to common infrastructure and describes domain-resolution disruption; its estimated reduction of available devices is distinct from control-server counts and does not prove complete cleanup or permanent service destruction. [Google Threat Intelligence Group 2026 f2, f3, f5, v1](../sources/AI%20infrastructure%20security/2026-10-17/IPIDEA%20disruption%20-%20Google%20Threat%20Intelligence%20January%202026.md).
- Barracuda's 2020 InterPlanetary Storm analysis estimates infected machines and identifies persistent node IDs; this predates the later takedown, and its unspecified measurement window and then-unclear end use prevent equating the estimate with later seller-advertised proxies. [Turjeman 2020 f1, f2, f3, v1](../sources/AI%20infrastructure%20security/2026-10-17/IPStorm%20IoT%20variant%20-%20Barracuda%202020.md).
- Sundvall and Brunsdon observe continuing ecosystem-wide residential-proxy DNS activity after the IPIDEA action, but distinguish aggregate query persistence from continued functionality of IPIDEA itself and leave intentional participation unresolved. [Sundvall 2026 f1, f3, v1](../sources/AI%20infrastructure%20security/2026-10-17/Residential%20Proxies%20in%20the%20Wild%20-%20Infoblox%202026.md).
- Santos traces an IPIDEA telemetry blackout to exhausted research accounts and unavailable top-ups, followed by recovered collection near prior scale; loss of measurement access did not establish that residential relay execution had ceased. [Santos 2026 f4, f5](../sources/AI%20infrastructure%20security/2026-10-17/Residential%20proxy%20and%20malware%20ecosystems%20-%20Bitsight%202026.md).

## Views

## Contradictions

## Key numbers

## Open questions

None linked.

## Gaps

These selected observation windows and allegations do not establish a complete live proxy census or verified loss of every command and replacement path.

## Sources

- [Your Phone is My Proxy: Detecting and Understanding Mobile Proxy Networks](../sources/AI%20infrastructure%20security/2026-10-17/Your%20Phone%20is%20My%20Proxy%20-%20Mobile%20Proxy%20Networks.md) · tier 1 · paper · 2021
- [Botnet Sizes: When Maths Meet Myths](../sources/AI%20infrastructure%20security/2026-10-17/Botnet%20Sizes%20-%20When%20Maths%20Meet%20Myths.md) · tier 2 · paper · 2021
- [No Place Like Home Network: Disrupting the World's Largest Residential Proxy Network](../sources/AI%20infrastructure%20security/2026-10-17/IPIDEA%20disruption%20-%20Google%20Threat%20Intelligence%20January%202026.md) · tier 2 · report · 2026
- [Resident Evil: Understanding Residential IP Proxy as a Dark Service](../sources/AI%20infrastructure%20security/2026-10-17/Resident%20Evil%20-%20Understanding%20Residential%20IP%20Proxy%20as%20a%20Dark%20Service.md) · tier 2 · paper · 2019
- [Residential Proxies in the Wild](../sources/AI%20infrastructure%20security/2026-10-17/Residential%20Proxies%20in%20the%20Wild%20-%20Infoblox%202026.md) · tier 2 · report · 2026
- [Shining Light into the Tunnel: Understanding and Classifying Network Traffic of Residential Proxies](../sources/AI%20infrastructure%20security/2026-10-17/Shining%20Light%20into%20the%20Tunnel%20-%20Residential%20Proxy%20Traffic.md) · tier 2 · paper · 2024
- [The Symbiosis of Residential Proxy Services and Malware Ecosystems](../sources/AI%20infrastructure%20security/2026-10-17/Residential%20proxy%20and%20malware%20ecosystems%20-%20Bitsight%202026.md) · tier 2 · report · 2026
- [United States v. YunHe Wang: Indictment](../sources/AI%20infrastructure%20security/2026-10-17/United%20States%20v%20YunHe%20Wang%20-%20911%20S5%20indictment.md) · tier 2 · report · 2023
- [Guidance on the 911 S5 Residential Proxy Service](../sources/AI%20infrastructure%20security/2026-10-17/Guidance%20on%20the%20911%20S5%20Residential%20Proxy%20Service.md) · tier 3 · report · 2024
- [Threat Spotlight: New InterPlanetary Storm variant targeting IoT devices](../sources/AI%20infrastructure%20security/2026-10-17/IPStorm%20IoT%20variant%20-%20Barracuda%202020.md) · tier 3 · post · 2020
