---
type: topic
title: "Recovery of damaged field devices"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-17
written-by: "gpt-6 (Codex; serving variant not exposed)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Recovery of damaged field devices

**Scope.** Destructive and accidental failures of modems, meters, control interfaces and field devices: replacement, supported local repair, shipping, installation, staffing and payer evidence. [[Service restoration and backup readiness after infrastructure failures]] covers wider recovery; [[Installed OT patchability and replacement cycles]] covers lifecycle replacement.

**Read this first.** This organizes existing source notes and preserves their original reading, edition, attribution and verification limits. The organizer did not recheck primary publications or reproduce experiments.

## Overview

- **Windstream describes free replacement modems and call-centre congestion after its October 2023 outage.** [Complaints for Kinetic — Windstream business responses on the October 2023 modem outage f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Windstream%20responses%20on%20the%20October%202023%20modem%20outage.md)

- **Plano reports a defective vendor update stopped more than 73,000 meter transmitters; this is an accidental failure comparator.** [Temporary Labor Services for Meter Readings for Customer Utility Services f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Temporary%20labor%20for%20meter%20reading%20after%20Plano%20MTU%20failure.md)

- **The satellite-modem guide documents customer installation using an existing dish and cables, without measuring delivery time or success rates.** [Je réinstalle le modem de mon Kit Satellite Type T1,T2 & T3 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Nordnet%20satellite%20modem%20reinstall%20guide%2022-03-a.md)

## Facts

### Destructive mechanisms, replacement scope and cost disclosure

- **Guerrero-Saade et al.** The analyzed payload is “ELF MIPS malware designed to wipe modems and routers” (Executive summary). As of March 2022; original analysis. [AcidRain | A Modem Wiper Rains Down on Europe f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/AcidRain%20-%20A%20Modem%20Wiper%20Rains%20Down%20on%20Europe.md)

- **Glavcom.** Management says it handled the consequences itself with qualified consultants: “ми справлялися самостійно” (section «Прикарпаттяобленерго»: слідами терористів). As of April 8, 2016; original company response through Glavcom. This establishes claimed responsibility, not the final allocation of converter costs. [Кібервійна проти України. Перші жертви і висновки f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cyberwar%20against%20Ukraine%20-%20first%20victims%20and%20conclusions.md)

- **Viasat.** Viasat reports the attack and loss of service had a “de minimis impact on our revenues and results of operations” (Russia and Ukraine, PDF p.30). As of the FY2022 annual report; original company financial assessment, without a separately itemized recovery expenditure. [Viasat Annual Report 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Viasat%20Annual%20Report%202022%20-%20KA-SAT%20financial%20disclosure.md)

- **Styczynski et al.** After unsuccessful operator/manufacturer restoration attempts, utilities had to “replace all targeted devices” (printed p.36; PDF p.38, note 156). As of the original 2016 account; repeats ICS-CERT. No count of converter units or completed-replacement date is given. [When the Lights Went Out: A Comprehensive Review of the 2015 Attacks on Ukrainian Critical Infrastructure f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/When%20the%20Lights%20Went%20Out%20-%20Ukrainian%20critical%20infrastructure.md)

- **Hansen et al.** The architecture analyzed includes “more than one million smart meters”, over 100 collectors and two meter-data-management systems (Abstract). As of September 2017; original study scope, not a count of devices actually bricked. [Security analysis of an advanced metering infrastructure f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Security%20analysis%20of%20an%20advanced%20metering%20infrastructure.md)

- **Black Lotus Labs.** The reported October 25–27, 2023 destructive event required a “hardware-based replacement” (Executive summary). Original investigation, published 2024; replacement statements partly derive from customer accounts. [The pumpkin eclipse f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/The%20pumpkin%20eclipse.md)

### Shipping, supported local repair and customer installation

- **Windstream Communications et al.** Windstream said it was “shipping free replacement modems” (November 6 responses, page 43). It described call-centre congestion during “10/25-10/30” and changes to the Go.Kinetic portal and automated telephone system. Original provider account, as of November 2023. [Complaints for Kinetic — Windstream business responses on the October 2023 modem outage f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Windstream%20responses%20on%20the%20October%202023%20modem%20outage.md)

- **Nordnet S.A.** The guide describes customer exchange of a modem using the existing installed dish, cables and activation information (pp.3–7). It introduces the process as “Je réinstalle le modem” (cover). As of the 2022 edition; original distributor instructions. This is replacement, not remote repair of an erased modem. [Je réinstalle le modem de mon Kit Satellite Type T1,T2 & T3 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Nordnet%20satellite%20modem%20reinstall%20guide%2022-03-a.md)

- **Solis.** Failed HMI updates leaving a blank display can enter the documented recovery workflow (Overview). The listed tools include the “Solis Firmware Upgrade stick”, a USB drive and correct model firmware (Hardware Requirements). As of March 18, 2025 modification; original maker procedure. [Blank Screen / HMI Corrupted 4G/5G Inverter f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Solis%20blank%20screen%20and%20corrupted%20HMI%20inverter%20recovery.md)

- **NotTelling2019 et al.** A participant reports successful T3280 installation “less than two days once I was able to talk to someone at Windstream” and says the visiting technician had 14 further installs scheduled that day (TheRealLeviathan64 update near top). Original self-report, October 2023 discussion, read October 16, 2026; neither the queue nor throughput was audited. [Solid red light on T3200 modem f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Solid%20red%20light%20on%20T3200%20modem%20-%20customer%20recovery%20reports.md)

- ENERCON describes advance modem procurement, temporary LTE connections, extra shifts and exceptional staffing after KA-SAT disruption. Its recovery account supplies no crew totals, daily replacement throughput or precisely dated completion tail. [Wind energy converters back online after disruption of satellite co f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Wind%20energy%20converters%20back%20online%20after%20disruption%20of%20satellite%20communication.md).

### Accidental meter-transmitter failure and the replacement schedule

- **City of Plano.** A November 2024 defective vendor patch “stopped over 73,000 MTUs from working” within an AMI system serving 87,000 water meters (Background). As of February 10, 2025; original city account. Accidental update, not an attributed cyberattack. [Temporary Labor Services for Meter Readings for Customer Utility Services f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Temporary%20labor%20for%20meter%20reading%20after%20Plano%20MTU%20failure.md)

- **City of Plano.** The contractor is to replace over 70,000 water-meter transmitters, with work planned “now through early 2026” (Replacement of Water Meter Transmitters Underway). As of the undated 2025 newsletter; original city schedule, not confirmed completion. [Plano City News: Celebrate Park and Recreation Month f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Plano%20water%20meter%20transmitter%20replacement%20underway.md)

## Views

## Contradictions

Differences in populations, periods and outcome definitions remain attached to the cited records; no pooled effect or failure rate is inferred.

## Key numbers

Numbers appear with their source-specific population and endpoint in Facts and Views.

## Open questions

## Gaps

Device counts, completed replacement, service restoration and total recovery expenditure are rarely reported together. Customer posts and provider statements retain their provenance; fleet-wide repair time cannot be inferred from one installation or an announced schedule.

## Sources

- [Complaints for Kinetic — Windstream business responses on the October 2023 modem outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Windstream%20responses%20on%20the%20October%202023%20modem%20outage.md) · tier 1 · webpage · 2023
- [Temporary Labor Services for Meter Readings for Customer Utility Services](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Temporary%20labor%20for%20meter%20reading%20after%20Plano%20MTU%20failure.md) · tier 1 · report · 2025
- [The pumpkin eclipse](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/The%20pumpkin%20eclipse.md) · tier 1 · report · 2024
- [Wind energy converters back online after disruption of satellite communication](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Wind%20energy%20converters%20back%20online%20after%20disruption%20of%20satellite%20communication.md) · tier 1 · article · 2022
- [AcidRain | A Modem Wiper Rains Down on Europe](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/AcidRain%20-%20A%20Modem%20Wiper%20Rains%20Down%20on%20Europe.md) · tier 2 · report · 2022
- [Plano City News: Celebrate Park and Recreation Month](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Plano%20water%20meter%20transmitter%20replacement%20underway.md) · tier 2 · webpage · undated
- [When the Lights Went Out: A Comprehensive Review of the 2015 Attacks on Ukrainian Critical Infrastructure](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/When%20the%20Lights%20Went%20Out%20-%20Ukrainian%20critical%20infrastructure.md) · tier 2 · report · 2016
- [Blank Screen / HMI Corrupted 4G/5G Inverter](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Solis%20blank%20screen%20and%20corrupted%20HMI%20inverter%20recovery.md) · tier 3 · webpage · undated
- [Je réinstalle le modem de mon Kit Satellite Type T1,T2 & T3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Nordnet%20satellite%20modem%20reinstall%20guide%2022-03-a.md) · tier 3 · report · 2022
- [Security analysis of an advanced metering infrastructure](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Security%20analysis%20of%20an%20advanced%20metering%20infrastructure.md) · tier 3 · paper · 2017
- [Solid red light on T3200 modem](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Solid%20red%20light%20on%20T3200%20modem%20-%20customer%20recovery%20reports.md) · tier 3 · post · 2023
- [Viasat Annual Report 2022](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Viasat%20Annual%20Report%202022%20-%20KA-SAT%20financial%20disclosure.md) · tier 3 · report · 2022
- [Кібервійна проти України. Перші жертви і висновки](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cyberwar%20against%20Ukraine%20-%20first%20victims%20and%20conclusions.md) · tier 3 · article · 2016
