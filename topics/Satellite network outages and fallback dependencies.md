---
type: topic
title: "Satellite network outages and fallback dependencies"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Satellite network outages and fallback dependencies

**Scope.** Non-adversarial satellite network failures, ground-system dependencies, external monitoring and effects on organizations using satellite as primary or backup connectivity. [[Satellite service revocation and circumvention]] covers deliberate provider restrictions; [[Emergency communications during prolonged outages]] covers emergency deployments; [[Shared infrastructure suppliers and fallback capacity]] covers substitution more generally.

**Read this first.** This topic organizes library source notes; the original documents were not reread in this organizer run. Operator disclosures, sampled traffic and participant reports measure different populations and recovery endpoints. Cause claims based on unnamed sources or external inference retain that attribution.

## Overview

- **Ground software can interrupt geographically distributed satellite service.** SpaceX attributes July 2025 disruption to core-network services; Eutelsat attributes its New Year outage to ground-segment software [SpaceX f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Nicolls%20-%20Starlink%20July%202025%20core%20software%20outage.md) [Eutelsat f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Eutelsat%20-%20OneWeb%20New%20Year%202024%20outage%20statement.md).
- **First traffic return differs from monitored completion.** Kentik observes July recovery beginning at 21:28 UTC; ThousandEyes reports staggered recovery and apparent completion at 21:44 UTC within its sample [Kentik f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Kentik%20-%20Starlink%20outage%20and%20Community%20Gateways.md) [ThousandEyes f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ThousandEyes%20-%20Starlink%20outage%20July%2024%202025.md).
- **Backup service can share a provider-wide failure.** Nome's utility reports disruption after adopting Starlink as terrestrial-cable backup; Kentik identifies both dependent gateways and a separate O3b fallback [Nome f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Nome%20Nugget%20-%20utility%20impact%20of%20July%202025%20Starlink%20outage.md) [Kentik f2–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Kentik%20-%20Starlink%20outage%20and%20Community%20Gateways.md).

## Facts

### Starlink: operator cause claims and measured windows

- Cloudflare observes an April 2023 decline just before midnight UTC on April 7 and recovery within two hours; the expired-ground-certificate explanation comes from Musk, not Cloudflare diagnosis [Cloudflare 2023 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Cloudflare%20-%20Starlink%20April%202023%20certificate%20outage.md).
- ThousandEyes measures approximately 01:25–02:10 UTC disruption on May 29, 2024 without corresponding public BGP changes; no operator-confirmed root cause is supplied [ThousandEyes 2024 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ThousandEyes%20-%20Starlink%20outage%20May%2029%202024.md).
- SpaceX's July 24, 2025 post names key internal core-network software and says mostly recovered after approximately 2.5 hours; it provides no component inventory or diagnostic record [Nicolls f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Nicolls%20-%20Starlink%20July%202025%20core%20software%20outage.md).
- Kentik measures July 24 traffic decline at 19:13 UTC and initial recovery at 21:28, plus downstream gateway route loss and Galápagos reversion to O3b [Kentik f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Kentik%20-%20Starlink%20outage%20and%20Community%20Gateways.md).
- ThousandEyes revises July onset to about 19:13 UTC, sees recovery around 21:31, most monitored locations back around 21:40 and apparent completion at 21:44. Its control-plane explanation is inference [ThousandEyes 2025 f1–f3/v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ThousandEyes%20-%20Starlink%20outage%20July%2024%202025.md).
- PCMag's later software-upgrade account relies on an industry source describing a reseller message; the original notice and load data were unavailable [PCMag f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PCMag%20-%20Starlink%20outage%20traced%20to%20network%20upgrade.md).
- Cloudflare's quarterly review observes July disruption and a separate September 15 window around 04:00–05:00 UTC with routing changes. September cause is not confirmed [Cloudflare 2025 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Cloudflare%20-%20Starlink%20July%20and%20September%202025%20measurements.md).
- Reuters attributes September frontline loss at 04:28 GMT and initial return about half an hour later to Brovdi. Its observed website acknowledgement supplies no cause [Reuters f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Reuters%20-%20September%202025%20Starlink%20frontline%20outage.md).

### OneWeb: global and terminal-specific events

- Eutelsat reports a 48-hour outage beginning December 31, 2024, attributed to ground-segment software, and nominal operation by January 2 publication [Eutelsat f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Eutelsat%20-%20OneWeb%20New%20Year%202024%20outage%20statement.md).
- The Register adds a spokesperson-confirmed day-366/GPS-to-UTC explanation and staged January 1/2 recovery; no implementation or diagnostic record is supplied [The Register f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Register%20-%20OneWeb%20leap-year%20outage%20explanation.md).
- A terminal user's April 2025 measurements describe recurring 30-second to roughly three-minute losses, with two-terminal pass correlations and a second-hand faulty-satellite acknowledgement. These are not constellation-wide durations [terminal observations f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Nick%20vs%20Networking%20-%20recurring%20OneWeb%20terminal%20dropouts.md).

### Named downstream consequences

- Brovdi's July frontline report describes 150 minutes of disruption and continued combat without live transmissions; its restoration update lacks a specified timezone [Brovdi f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Brovdi%20-%20July%202025%20Starlink%20frontline%20outage.md).
- KNOM reports Nome adopted Starlink as GCI backup and quotes utility loss of remote computers/phones during July 24, followed by reconnection issues for days. Exact service endpoints and terminal counts are absent [Nome f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Nome%20Nugget%20-%20utility%20impact%20of%20July%202025%20Starlink%20outage.md).

## Views

- Brovdi recommends diversifying communication paths [Brovdi v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Brovdi%20-%20July%202025%20Starlink%20frontline%20outage.md). Kentik's hidden-transit-dependency claim and ThousandEyes' control-plane diagnosis are expressly inferences, without operator forensic confirmation [Kentik v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Kentik%20-%20Starlink%20outage%20and%20Community%20Gateways.md) [ThousandEyes v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ThousandEyes%20-%20Starlink%20outage%20July%2024%202025.md).

## Contradictions

Kentik, Cloudflare, ThousandEyes and the operator use different sampled populations and approximate endpoints. Their first-return, mostly-recovered and apparent-completion statements should not be collapsed into a universal terminal recovery time.

## Key numbers

- July 24 sampled decline around 19:13 UTC; first traffic return at 21:28 in Kentik and apparent completion at 21:44 within ThousandEyes monitoring [Kentik f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Kentik%20-%20Starlink%20outage%20and%20Community%20Gateways.md) [ThousandEyes f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ThousandEyes%20-%20Starlink%20outage%20July%2024%202025.md).
- OneWeb's 48 hours is the operator's outage description, not a measured all-terminal distribution [Eutelsat f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Eutelsat%20-%20OneWeb%20New%20Year%202024%20outage%20statement.md).

## Open questions

## Gaps

Detailed operator postmortems, monitoring sample denominators, independent remediation tests and sustained alternative-provider capacity remain unavailable.

## Sources

- [The Starlink Outage and Its Impact on Community Gateways](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Kentik%20-%20Starlink%20outage%20and%20Community%20Gateways.md) · tier 1 · post · 2025
- [Starlink Outage Analysis: July 24, 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ThousandEyes%20-%20Starlink%20outage%20July%2024%202025.md) · tier 1 · post · 2025

- [Starlink ліг по всьому фронту.](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Brovdi%20-%20July%202025%20Starlink%20frontline%20outage.md) · tier 2 · post · 2025
- [Q2 2023 Internet disruption summary](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Cloudflare%20-%20Starlink%20April%202023%20certificate%20outage.md) · tier 2 · post · 2023
- [Online outages: Q3 2025 Internet disruption summary](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Cloudflare%20-%20Starlink%20July%20and%20September%202025%20measurements.md) · tier 2 · post · 2025
- [Eutelsat statement on OneWeb temporary outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Eutelsat%20-%20OneWeb%20New%20Year%202024%20outage%20statement.md) · tier 2 · post · 2025
- [It’s not Rocket Science – Tracking performance of OneWeb terminals](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Nick%20vs%20Networking%20-%20recurring%20OneWeb%20terminal%20dropouts.md) · tier 3 · post · 2025
- [Starlink has now mostly recovered from the network outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Nicolls%20-%20Starlink%20July%202025%20core%20software%20outage.md) · tier 2 · post · 2025
- [Quintillion cable outage stretches into the seventh month](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Nome%20Nugget%20-%20utility%20impact%20of%20July%202025%20Starlink%20outage.md) · tier 2 · article · 2025
- [SpaceX Traces Starlink Outage to Network Upgrade](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/PCMag%20-%20Starlink%20outage%20traced%20to%20network%20upgrade.md) · tier 2 · article · 2025
- [Eutelsat OneWeb blames 366th day for 48-hour date disaster](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Register%20-%20OneWeb%20leap-year%20outage%20explanation.md) · tier 2 · article · 2025
- [Musk’s Starlink service back up after brief outage affects thousands of users](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Reuters%20-%20September%202025%20Starlink%20frontline%20outage.md) · tier 3 · article · 2025
- [Starlink Outage Analysis: May 29, 2024](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ThousandEyes%20-%20Starlink%20outage%20May%2029%202024.md) · tier 2 · post · 2024