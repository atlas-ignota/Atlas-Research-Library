---
type: topic
title: "Smart-meter remote switching, attack exposure and recovery"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Smart-meter remote switching, attack exposure and recovery

**Scope.** AMI remote-disconnect enablement, command permissions, switching-rate controls, laboratory attack timing, actual mass-disconnection records and restoration limits. [[Recovery of damaged field devices]] covers destructive failures; [[Distributed energy resource compromise and grid stability]] covers modeled electrical consequences.

**Read this first.** This topic organizes existing library source notes, preserving their reading, edition and attribution limits. It does not newly verify the underlying records.

## Overview

- **Installed meters and disconnect-enabled meters differ.** DOE's recipient reports separately count them. [DOE AMI f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/AMI%20and%20Customer%20Systems%20-%20Results%20from%20SGIG.md)
- **Switching speed is setup-specific.** A roughly twenty-meter Itron mesh yielded approximately ten-second remote-disconnect timing, without establishing national throughput. [AMI risk tool f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/A%20Risk%20Assessment%20Tool%20for%20Advanced%20Metering%20Infrastructures.md)
- **Documented permissions and rate checks require configuration.** Landis+Gyr documents roles and optional halt-process velocity checks. [Command Center guide f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Command%20Center%20Setup%20-%20Landis%20and%20Gyr%208.0.md)

- **Wrongful service disconnection can begin with customer-account validation.** The Origin judgment records an impersonated account change followed by an online move-out request and roughly 26 hours without power; it does not establish AI involvement. [Origin f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Origin%20Energy%20impersonation%20and%20wrongful%20disconnection%20-%20VSC%202025.md)

## Facts

### Deployment, enablement and administrative authority

- DOE's 64-project programme covers more than 16.3 million installed meters and separately reports remote-switch enablement; fewer than half of 55 enabling utilities enabled at least 90% of their meters. [DOE AMI f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/AMI%20and%20Customer%20Systems%20-%20Results%20from%20SGIG.md)
- Landis+Gyr documents role-based endpoint-command authority and separate connect/disconnect velocity checks; halting disconnect commands depends on selecting Halt Process. [Landis+Gyr guide f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Command%20Center%20Setup%20-%20Landis%20and%20Gyr%208.0.md)
- EIA reports 140,491,981 AMI meters out of 168,085,999 meters across technologies in 2024; neither count establishes disconnect enablement. [EIA 2024 data f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Form%20EIA-861%20Detailed%20Data%20Files%20-%20Advanced%20Meter%20Counts.md)
- Victoria's Supreme Court finds an impersonator obtained account-contact changes on June 8, 2022 after failed validation; a later online move-out request led to roughly 26 hours' disconnection. This was an isolated customer case with no established AI or voice cloning. Origin reports adding OTP/full-identification requirements, without evidence here of later blocking performance. [Origin judgment f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Origin%20Energy%20impersonation%20and%20wrongful%20disconnection%20-%20VSC%202025.md)

### Attack timing, countermeasures and incidents

- Shawly and colleagues measured approximately ten-second remote-disconnect timing on an RF mesh of about twenty Itron meters; this does not establish national switching throughput. [Shawly et al. f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/A%20Risk%20Assessment%20Tool%20for%20Advanced%20Metering%20Infrastructures.md)
- Temple and colleagues evaluate random delay at each meter before switching; the modeled countermeasure does not establish rollout or attacker-resistant configuration. [Temple et al. f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Delay%20Makes%20a%20Difference%20-%20Remote%20Meter%20Disconnect%20Attack.md)
- NIST identifies unauthorized outages as a possible remote-disconnect consequence; this is threat identification rather than an incident count. [NIST 2014 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Guidelines%20for%20Smart%20Grid%20Cybersecurity%20-%20NISTIR%207628%20Revision%201.md)
- Mandiant's 2021 case study describes an Internet-origin authorized assessment of a statewide smart-grid environment; its objective alone does not prove fleet-wide switch reachability. [Mandiant assessment f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Hacking%20Operational%20Technology%20for%20Defense%20-%20Smart%20Meter%20Red%20Team.md)
- CISA's June 2026 Aclara advisory describes parameter changes and unrestricted communications-system restarts before the specified firmware fix; it does not demonstrate supply-disconnect actuation. [CISA Aclara f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Hubbell%20Aclara%20Metrum%20Cellular%20Web%20Interface%20-%20CISA%202026.md)
- India's energy committee repeats an earlier approximately 150,000-connection Uttar Pradesh disconnection account from August 2020; it is not an independent exact count competing with UPERC's 158,703. [Indian committee 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/India%20Energy%20Committee%20-%20Uttar%20Pradesh%20Smart%20Meter%20Disconnection%20Follow-up.md)

- Remote Control of Smart Meters implements a PowerWorld example with six customer buildings at 10–50 kW individual loads. Its modeled electrical example does not establish a national remotely controllable fleet. [Remote Control study f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Remote%20Control%20of%20Smart%20Meters%20-%20Friend%20or%20Foe.md)
- The GB smart-meter security design assigns supplier-specific critical-command signing identities separately from DCC transport authentication; these are separate control roles. [GB design f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/The%20smart%20security%20behind%20the%20GB%20Smart%20Metering%20System.md)
- The Uttar Pradesh inquiry records 158,703 affected meter connections on August 12, 2020. This is an actual event population, distinct from installed smart-meter totals. [Smart-meter inquiry f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/UPERC%20Order%20on%20Smart%20Meter%20Supply%20Failure%20-%2025%20August%202020.md)
- Who Controls the off Switch? explicitly models meters controlled from one head-end. That shared-control premise is a threat-model assumption rather than proof all installed systems share one control point. [Off Switch study f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Who%20Controls%20the%20Off%20Switch.md)

## Views

## Contradictions

The evidence retains its separate populations, endpoints and source status; no pooled estimate is supplied.

## Key numbers

Numbers remain attached to their source, date and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

- No complete national census of enabled disconnect switches or validated fleet recovery throughput is established. A communications restart vulnerability is not evidence of supply-disconnect authority.

## Sources
- [Advanced Metering Infrastructure and Customer Systems: Results from the Smart Grid Investment Grant Program](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/AMI%20and%20Customer%20Systems%20-%20Results%20from%20SGIG.md) · tier 1 · report · 2016
- [Guidelines for smart grid cybersecurity](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Guidelines%20for%20Smart%20Grid%20Cybersecurity%20-%20NISTIR%207628%20Revision%201.md) · tier 1 · report · 2014
- [Failure of electricity supply to consumers having smart meters installed in the premises in violation of the UPERC Electricity Supply Code, 2005, Standards of Performance Regulations and non-compliance of the Conditions of the Distribution License](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/UPERC%20Order%20on%20Smart%20Meter%20Supply%20Failure%20-%2025%20August%202020.md) · tier 1 · report · 2020

- [A risk assessment tool for advanced metering infrastructures](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/A%20Risk%20Assessment%20Tool%20for%20Advanced%20Metering%20Infrastructures.md) · tier 2 · paper · 2014
- [Command Center Setup — Command Center 8.0 RF Help](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Command%20Center%20Setup%20-%20Landis%20and%20Gyr%208.0.md) · tier 2 · webpage
- [Delay makes a difference: Smart grid resilience under remote meter disconnect attack](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Delay%20Makes%20a%20Difference%20-%20Remote%20Meter%20Disconnect%20Attack.md) · tier 2 · paper · 2013
- [Annual Electric Power Industry Report, Form EIA-861 detailed data files](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Form%20EIA-861%20Detailed%20Data%20Files%20-%20Advanced%20Meter%20Counts.md) · tier 2 · dataset · 2026
- [Hacking Operational Technology for Defense: Lessons Learned From OT Red Teaming Smart Meter Control Infrastructure](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Hacking%20Operational%20Technology%20for%20Defense%20-%20Smart%20Meter%20Red%20Team.md) · tier 2 · post · 2021
- [Hubbell Aclara Metrum Cellular Web Interface](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Hubbell%20Aclara%20Metrum%20Cellular%20Web%20Interface%20-%20CISA%202026.md) · tier 3 · report · 2026
- [Twenty-Third Report: Ministry of Power — Action Taken by the Government on recommendations in the Seventh Report on Demands for Grants (2021–22)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/India%20Energy%20Committee%20-%20Uttar%20Pradesh%20Smart%20Meter%20Disconnection%20Follow-up.md) · tier 2 · report · 2022
- [Essential Services Commission v Origin Energy Electricity Limited & Ors [2025] VSC 130](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Origin%20Energy%20impersonation%20and%20wrongful%20disconnection%20-%20VSC%202025.md) · tier 2 · report · 2025
- [Remote Control of Smart Meters: Friend or Foe?](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Remote%20Control%20of%20Smart%20Meters%20-%20Friend%20or%20Foe.md) · tier 2 · paper · 2011
- [The smart security behind the GB Smart Metering System](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/The%20smart%20security%20behind%20the%20GB%20Smart%20Metering%20System.md) · tier 2 · post · 2016
- [Who Controls the off Switch?](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Who%20Controls%20the%20Off%20Switch.md) · tier 2 · paper · 2010