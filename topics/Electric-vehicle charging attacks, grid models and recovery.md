---
type: topic
title: "Electric-vehicle charging attacks, grid models and recovery"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-11-05
written-by: "gpt-6.1-sol"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Electric-vehicle charging attacks, grid models and recovery

**Scope.** Demonstrated charger access, manufacturer/cloud command authority, CCS radio disruption, conditional grid simulations, randomization duties and recovery. [[Distributed energy resource compromise and grid stability]] holds the wider DER comparison; [[Large computational loads, ride-through and grid stability]] covers broader load behavior and operator duties.

**Read this first.** These are attributed library readings. Device exploits, modeled fleets and proposed or documented protections test different links; no source here demonstrates the complete path from hostile fleet acquisition to prolonged grid-wide outage.

## Overview

- **Local service disruption is demonstrated with a bounded recovery dependency.** Brokenwire interrupts three cars at once and requires unplugging/re-authentication in tested sessions; its 47-metre result does not measure aggregate grid MW. [Köhler et al. 2023 f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Brokenwire%20-%20Wireless%20disruption%20of%20CCS%20EV%20charging.md)

- **Device command access does not establish fleet electrical authority.** Contest exploits and vendor-management weaknesses identify concrete access paths, without synchronized fleet MW, geography or grid consequences. [Kaliyanakis 2024 f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Autel%20Maxicharger%20-%20Pwn2Own%202024%20exploitation%20and%20patches.md) [Saposnik 2025 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/EV%20charger%20vendor%20shadow%20backchannels%20-%20SaiFlow%202025.md) [Childs 2026 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Pwn2Own%20Automotive%202026%20-%20final%20results.md)

- **Modeled outcomes depend on power factor, network scale and controls.** Sayed and Sandia use different grid/attack assumptions; Sygensys’s future simultaneous-activation arithmetic is neither a measured disturbance nor a failure threshold. [EV impact f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Electric%20Vehicle%20Attack%20Impact%20on%20Power%20Grid%20Operation.md) [Sandia f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Cybersecurity%20for%20Electric%20Vehicle%20Charging%20Infrastructure%20-%20SAND2022-9315.md) [Sygensys 2022 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/REV%20-%20EV%20charging%20short%20term%20stability%20study%20for%20National%20Grid%20ESO.md)

- **Randomization is conditional and simulated mitigation has its own clock.** UK charging rules allow response-DSR and override exceptions; the edge-defense result assumes a detection window and trusted local defense. [United Kingdom 2021 f5–f7](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Electric%20Vehicles%20Smart%20Charge%20Points%20Regulations%202021.md) [EV edge defense f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Edge-Based%20Detection%20of%20Oscillatory%20Load%20Attacks%20from%20EV%20Charging%20Stations.md)

## Facts

### Device access, shared authority and local recovery

- ZDI's Autel Maxicharger account documents two attacks on firmware v1.32 and compares the patched v1.35; the advisories specify network-adjacent BLE attackers. Named US/EU fixes establish patch availability, without installed-fleet uptake, internet-wide control or an exact patch-release date. [Kaliyanakis 2024 f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Autel%20Maxicharger%20-%20Pwn2Own%202024%20exploitation%20and%20patches.md)

- Köhler and colleagues' Brokenwire experiments cover eight vehicles and twenty chargers, with three cars interrupted simultaneously in one test. A 47-metre radio result uses just under 700 mW transmitter power; resumption required unplugging and reauthentication. These are local CCS service disruptions and recovery dependencies, without measured aggregate grid-load switching. [Köhler et al. 2023 f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Brokenwire%20-%20Wireless%20disruption%20of%20CCS%20EV%20charging.md)

- SaiFlow reports missing ownership authorization in a vendor proxy carrying start, stop, reset and maximum-current commands, including after a CPO selected a different CSMS; a separate MQTT design shared credentials across users. Vendor names, controlled device counts and contemporaneous MW are absent, so demonstrated command paths do not establish fleet electrical authority. [Saposnik 2025 f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/EV%20charger%20vendor%20shadow%20backchannels%20-%20SaiFlow%202025.md)

- ZDI's 2024 Pwn2Own results record successful demonstrations against multiple charger models. The reported 49 unique zero-days cover all automotive contest categories, rather than 49 charger flaws; fleet access, concurrent MW and grid effects were not evaluated. [Childs 2024 f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Pwn2Own%20Automotive%202024%20-%20final%20results.md)

- ZDI's 2026 contest records include Grizzl-E, Alpitronic and Autel charger demonstrations. Its 76 unique zero-days are the whole-event total; device exploit success supplies no fleet-control or electrical-consequence measurement. [Childs 2026 f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Pwn2Own%20Automotive%202026%20-%20final%20results.md)

- Stykas's six-brand 2021 charger study reports locking, unsigned remote firmware and tenant-admin escalation, while stating that all API flaws were remediated. Growatt's roughly 2.9 million platform devices were not established as EV chargers, and ChargePoint's business reach was not tested unauthorized switching authority. [Stykas 2021 f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Smart%20car%20chargers%20-%20Plug-n-play%20for%20hackers.md)

- SaiFlow's ABB ChargerSync account limits its provisioning bypass to a charger not already bound/provisioned. Its timeline separately reports vulnerable APIs disabled April 19, 2023, file-import API revision May 27 and OCPP Security Profile 1-2 support May 31; credential rotation is also reported. These researcher-reported mitigation milestones establish neither malicious field exploitation nor successful fleet-wide retesting. [SaiFlow ChargerSync f1-f2; v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/ABB%20ChargerSync%20-%20Authorization%20Failures%20and%20Dated%20Mitigations.md)

- SaiFlow says its OCPP/WebSocket attack was tested against multiple known CSMS providers, without a complete count, selection method or provider list. A demonstration simulates the original charge-point connection and the example implementation is Steve. This controlled vendor account supports session-ambiguity mechanisms, without measured field energy loss, grid outage or completed mitigation rollout. [SaiFlow OCPP f1-f2; v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/OCPP%20Sessions%20-%20Simulated%20Disruption%20and%20Offline%20Tradeoffs.md)

### Conditional electrical consequences

- Sygensys's REV report uses separate transmission and distribution models without co-simulation. Its 2035 estimate of a 1.7–3.6 GW step assumes 2% simultaneous activation among 12–26 million EVs with 7 kW chargers; this is future capacity arithmetic, without concurrent grid demand or a failure threshold. The historical 404 MW midnight step is not attributed solely to EVs. [Sygensys 2022 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/REV%20-%20EV%20charging%20short%20term%20stability%20study%20for%20National%20Grid%20ESO.md)

| Work and model | Assumed disturbance and reported outcome | What the design supports |
|---|---|---|
| Sayed et al.; 2021 preprint, 2022 journal version; 7- and 9-bus systems | EV load assumes power factor 0.6 lagging. One 7-bus comparison destabilizes at 30 MW/50 MVA while recovering from 48 MW/60 MVA of residential load. | Active-power totals conceal different reactive-power assumptions. No evidence that an application compromise can impose those properties on deployed chargers. [EV impact f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Electric%20Vehicle%20Attack%20Impact%20on%20Power%20Grid%20Operation.md) |
| Sandia-led national-lab assessment, 2022; more than 20,000-bus WECC planning model, about 163 GW demand | Removing 8,600 MW of EV demand produces about 30 MW generation and 466 MW additional load trips in a ten-second observation. Selected 500 MW oscillation cases produce no generation trips and about 20 MW load trips in distributed cases over fifty seconds. | Limited bulk consequences in selected modeled cases, alongside protective customer interruptions. Short observation windows, chosen open-loop manipulations, and excluded charger ramps/communications latency limit inference. [Sandia f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Cybersecurity%20for%20Electric%20Vehicle%20Charging%20Infrastructure%20-%20SAND2022-9315.md) |

### Randomization and proposed defenses

- The UK's 2021 smart-charge-point regulations require default randomized delays up to 600 seconds and support up to 1,800 seconds, with response-DSR, consumer-override and equivalent-randomization exceptions. Public/rapid chargers are excluded, and the separate security sales requirement starts December 30, 2022; this is neither a universal retrofit nor an unconditional independent barrier to synchronized commands. [United Kingdom 2021 f2–f7, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Electric%20Vehicles%20Smart%20Charge%20Points%20Regulations%202021.md)

- BSI's PAS 1878:2021 specifies a GB default random offset of 0–600 seconds, support for 1,800 seconds, fast-response exceptions and consumer override. Its successor edition was published April 30, 2026 with revised architecture; continuity of individual 2021 clauses into that edition has not been verified. [BSI f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/PAS%201878%20-%20appliance%20architecture%202021%20and%202026%20edition%20status.md)

Sarieddine and colleagues' EV defense uses virtualized communications and Hypersim dynamic-load blocks for chargers. In a 9-bus example, the assumed detection window is five seconds; damping begins after one further second and normal-range recovery takes two seconds after detection. This is a co-simulation result under a trusted local-defense assumption. It is not one second from attack onset or a physical multi-megawatt fleet restoration. The source note flags inconsistent load totals across passages, so no derived charger count is adopted here. [EV edge defense f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Edge-Based%20Detection%20of%20Oscillatory%20Load%20Attacks%20from%20EV%20Charging%20Stations.md).

## Views

| Who | Assessment | Evidence limits |
|---|---|---|
| Sarieddine et al. | Local detection and randomized delays can reduce synchronized charging effects. | Co-simulation under an assumed trusted local defense, without demonstrated nonoverridable installed protection. [EV edge-defense v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Edge-Based%20Detection%20of%20Oscillatory%20Load%20Attacks%20from%20EV%20Charging%20Stations.md) |

## Contradictions

The studies use different power factors, operating conditions, topologies, protection and observation windows. Their reported MW and disruption endpoints do not define a pooled blackout threshold.

## Key numbers

| Number | Definition and location | Interpretation boundary |
|---|---|---|
| 5 seconds + subsequent response | Assumed detection window; damping after another second, normal-range recovery after two, EV edge-defense §4.2. [EV edge-defense f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Edge-Based%20Detection%20of%20Oscillatory%20Load%20Attacks%20from%20EV%20Charging%20Stations.md) | Separate detection and response clocks in simulation; do not add onset and recovery as sequential independent intervals. |

## Open questions

No directly matching existing Q-note was identified in the parent’s source-note synthesis.

## Gaps

Concurrent controllable charging MW, command geography, deployed patch uptake, hostile-firmware physical protection, field-tested defense latency and complete fleet recovery remain unmeasured by the reported device tests and models.

## Sources

- [Cybersecurity for Electric Vehicle Charging Infrastructure](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Cybersecurity%20for%20Electric%20Vehicle%20Charging%20Infrastructure%20-%20SAND2022-9315.md) · tier 1 · report · 2022
- [Edge-based detection and localization of adversarial oscillatory load attacks orchestrated by compromised EV charging stations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Edge-Based%20Detection%20of%20Oscillatory%20Load%20Attacks%20from%20EV%20Charging%20Stations.md) · tier 1 · paper · 2024
- [Electric vehicle attack impact on power grid operation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-13/Electric%20Vehicle%20Attack%20Impact%20on%20Power%20Grid%20Operation.md) · tier 1 · paper · 2022
- [Brokenwire: Wireless Disruption of CCS Electric Vehicle Charging](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Brokenwire%20-%20Wireless%20disruption%20of%20CCS%20EV%20charging.md) · tier 1 · paper · 2023
- [The Electric Vehicles (Smart Charge Points) Regulations 2021](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Electric%20Vehicles%20Smart%20Charge%20Points%20Regulations%202021.md) · tier 1 · legislation · 2021
- [Resilient Electric Vehicle Charging (REV): Work Package 2 Report Prepared For National Grid ESO - The impact of Electric Vehicle charging on grid short term frequency and voltage stability, and cascade fault prevention and recovery](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/REV%20-%20EV%20charging%20short%20term%20stability%20study%20for%20National%20Grid%20ESO.md) · tier 1 · report · 2022
- [From Pwn2Own Automotive: Taking Over the Autel Maxicharger](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Autel%20Maxicharger%20-%20Pwn2Own%202024%20exploitation%20and%20patches.md) · tier 2 · post · 2024
- [Exploiting Hidden Supply-Chain Vulnerabilities to Attack EV Chargers and CPOs](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/EV%20charger%20vendor%20shadow%20backchannels%20-%20SaiFlow%202025.md) · tier 2 · post · 2025
- [PAS 1878:2021 - Energy smart appliances - System functionality and architecture - Specification](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/PAS%201878%20-%20appliance%20architecture%202021%20and%202026%20edition%20status.md) · tier 2 · standard · 2021
- [Pwn2Own Automotive 2024 - Day Three Results](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Pwn2Own%20Automotive%202024%20-%20final%20results.md) · tier 3 · post · 2024
- [Pwn2Own Automotive 2026 – Day Three Results and the Master of Pwn](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Pwn2Own%20Automotive%202026%20-%20final%20results.md) · tier 3 · post · 2026
- [Smart car chargers. Plug-n-play for hackers?](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Smart%20car%20chargers%20-%20Plug-n-play%20for%20hackers.md) · tier 2 · post · 2021
- [The Impact of API Vulnerabilities on CSMS Services & Charging Network Operators – The Use Case of ABB ChargerSync](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/ABB%20ChargerSync%20-%20Authorization%20Failures%20and%20Dated%20Mitigations.md) · tier 2 · article · 2025
- [How Mishandling of WebSockets Can Cause DoS and Energy Theft](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/OCPP%20Sessions%20-%20Simulated%20Disruption%20and%20Offline%20Tradeoffs.md) · tier 2 · article · 2025
