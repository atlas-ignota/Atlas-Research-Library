---
type: topic
title: "Grid protection redundancy and common-cause dependencies"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-11-05
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Grid protection redundancy and common-cause dependencies

**Scope.** Shared sensing, configuration, station power, wiring and final-actuation dependencies in protective schemes and local backup regulation, including diversity requirements and safe rundown. [[Software-independent grid protection]] covers the wider damage-pathway and fixed-function component record; [[Protective relay reliability and maintenance]] covers ordinary reliability.

## Overview

- **Western Power's March 2024 design guidance requires fully independent schemes of differing principle.** Its specified separation includes trip circuits, CT/VT secondaries, supplies, signalling and wiring. [Western Power 2024 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Protection%20Design%20-%20Western%20Power%202024.md)
- **GE's January 2026 EnerVista notice identifies a shared configuration-tool exposure with a stated mitigation boundary.** Pre-8.70 package handling can send incorrect files; UR devices at 8.60 or later validate firmware. [GE Vernova Product Security Incident Response Team 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/UR%20IED%20and%20EnerVista%20UR%20Setup%20vulnerabilities%20-%20GES-2025-005.md)
- **Settings review and planning studies impose particular process duties.** PRC-027-1 requires settings review, and TPL-001-5.1 P5 studies delayed clearing after specified protection failures; neither cited provision alone establishes complete independent channels. [North American Electric Reliability Corporation 2015 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PRC-027-1%20-%20Protection%20settings%20coordination.md) [North American Electric Reliability Corporation 2020 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/TPL-001-5.1%20-%20Protection%20single%20points%20of%20failure.md)

- **Actual failure can defeat nominally separate trips through one shared component.** PREB finds primary, backup and breaker-failure trips depended on the same rodent-damaged cable, with corrective separation confirmed later. [PREB f2–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Puerto%20Rico%20blackout%20-%20PREB%20final%20findings%20September%202026.md)

- **Simulated backup regulation retains its own trusted path.** Witkowski’s substation model assumes surviving measurement, drive and setpoint inputs; the reported post-incident voltage window does not validate controller eradication or all power-quality requirements. [Substation backup regulation f1-f2; Summary](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Substation%20Backup%20Regulation%20-%20Simulated%20Recovery%20and%20Scope%20Limits.md)

## Facts

### Redundancy, diversity and coordinated application

PSRC I19 records historical digital/electromechanical hybrid protection without a prevalence denominator. It also describes an A/B Ethernet architecture with an RTU/HMI/historian path to either relay and a retold 2004 event where redundant electromechanical relays shared one failed auxiliary relay. Its examples distinguish component redundancy from shared access and final actuation, but do not establish actual configuration privileges or a cyber exploit. The report's protection-security terminology concerns ordinary protection behavior rather than cybersecurity. [PSRC I19 f1–f4; Methods and limits](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Redundancy%20Considerations%20for%20Protective%20Relaying%20Systems%20-%20PSRC%202010.md).

Newton-Evans' May 2016 interim release concerns 59 large/mid-size North American utilities and specifically microprocessor-based terminals. Its chart labels no redundancy at 49% distribution, 12% subtransmission, 9% transmission and 11% generator; same manufacturer/different operating principles is 21%, 30%, 32% and 14%, respectively. These are utility-response categories, with application-specific denominators and selection rules unreported. Unlabelled bars are not quantified here; no asset share, software-free share or present trend follows. [Newton-Evans f1–f3; Summary; Methods and limits](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Relay%20redundancy%20survey%20-%20Newton-Evans%202016.md).

NERC/MRO's 2020 lesson documents anonymized DCB misoperations when opposite terminals use technologies with different blocking/detection timing: an electromechanical blocking path can begin within a quarter cycle while most, not all, microprocessor relays need roughly a cycle to detect a fault. This is a mechanism-backed incident lesson, not a measured frequency or cyber test. Its preference for matching opposite ends of one DCB scheme does not compare diverse complete parallel A/B systems; the source note labels that distinction as a library interpretation. [NERC/MRO f1–f2, v1–v2; Methods and limits](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Mixing%20Relay%20Technologies%20in%20Directional%20Comparison%20Blocking%20Schemes.md).

- ASD's CI Fortify guide recommends that physically separated OT networks share no active network or compute infrastructure with non-OT systems, with supporting power not controllable from noncritical networks; this is broader OT guidance rather than a grid validation test. [CI Fortify – Advice for isolating vital systems c2i-20261015-168-f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CI%20Fortify%20%E2%80%93%20Advice%20for%20isolating%20vital%20systems.md).

- NERC PRC-027-1 requires review of developed protection settings through the settings-development process; the requirement itself does not establish independent configuration channels. [North American Electric Reliability Corporation 2015 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PRC-027-1%20-%20Protection%20settings%20coordination.md)

- GE's January 2026 notice says pre-8.70 EnerVista Setup can send incorrect firmware files through package-path handling; UR devices at 8.60 or later validate firmware, reducing impact. [GE Vernova Product Security Incident Response Team 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/UR%20IED%20and%20EnerVista%20UR%20Setup%20vulnerabilities%20-%20GES-2025-005.md)

- Western Power's March 2024 guidance specifies fully independent schemes of differing principle, including separate trip circuits, CT/VT secondaries, supplies, signalling and wiring. [Western Power 2024 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Protection%20Design%20-%20Western%20Power%202024.md)

- NERC TPL-001-5.1's P5 event studies delayed clearing after a nonredundant protection-component failure accompanying a single-line-to-ground fault; this study requirement does not itself prescribe universal duplicate hardware. [North American Electric Reliability Corporation 2020 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/TPL-001-5.1%20-%20Protection%20single%20points%20of%20failure.md)

- INL’s 2020 CCF update reports complete common-cause failures averaging five annually in 1997–2001 and one or fewer in each of the last two grouped periods. Weighted degradation, timing and shared-cause factors prevent ranking failure parameters by raw counts alone. [Ma 2022 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/CCF%20Parameter%20Estimations%20-%202020%20Update%20Revision%201.md)

- Hydro One/SEL's 2012 paper warns that backup logic waiting for total differential-channel failure can produce an extremely delayed trip or failure to trip under intermittent faults. This is a conditional scheme finding, without an incident-frequency estimate. [Hodder et al. 2012 f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Backup%20for%20Line%20Current%20Differential%20Protection%20-%20Hydro%20One%20SEL%202012.md)
- AEP/SEL's 2014 scheme paper says loss of a blocking channel can cause external-fault overtripping, whereas lost POTT permission leaves local underreaching or time-delayed backup paths. High-speed full-line coverage and any remaining trip capability are separate endpoints. [Tucker et al. 2014 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Coordinating%20Dissimilar%20Line%20Relays%20-%20AEP%20SEL%202014.md)

- The Ethernet teleprotection report explains that multiplexing lets one failure affect multiple applications; cited availability objectives are not newly measured availability. [Teleprotection report f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Ethernet%20Circuits%20Applied%20to%20Teleprotection%20-%20IEEE%20PSRC%20H32%202020.md)
- Burkes and Webb emulate timing spoofing by delaying IRIG-B in hardware-in-the-loop; the tested timing-slave arrangement still tripped with 1 ms bias, adding 8.33 ms in that example. [Burkes and Webb f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GPS%20manipulation%20of%20differential%20and%20traveling%20wave%20relays%20-%20Burkes%20Webb.md)
- NASPI distinguishes conventional trips not requiring precise time from timing-dependent fault-location/synchrophasor controls; it does not exempt every differential or process-bus scheme. [NASPI 2017 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Grid%20time%20synchronization%20functions%20and%20resilience%20-%20NASPI%202017.md)
- EPRI's 2017 account describes leased teleprotection circuits, sometimes the only path on non-BES lines, and analog/TDM replacement difficulty; it provides no 2026 national sunset date. [EPRI leased circuits f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Leased%20Circuit%20Requirements%20for%20Protective%20Relaying%20-%20EPRI%202017.md)
- Kasztenny and colleagues explain apparent differential current from channel asymmetry and a specified fallback inhibiting differential functions; this is design behavior rather than an observed uncleared fault. [Kasztenny et al. f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Line%20current%20differential%20fallback%20after%20timing%20loss%20-%20Kasztenny%202012.md)
- NERC's phase-comparison incident traced an erroneous 345-kV trip to unequal channel delays across a route including third-party networks; the owner replaced the scheme and eliminated those leased channels on the affected line. [NERC channel delay f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Phase%20Comparison%20Channel%20Delay%20-%20NERC%202010.md)
- The line-current differential communication study explicitly excludes delay and packet-drop attacks from IPsec's coverage. Authentication and encryption do not resolve those availability/timing threats. [Secure line communication f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Secure%20Communication%20for%20Line%20Differential%20Protection%20-%20Aichhorn%202018.md)
- Siemens' SWT 3000 manual includes lost/unwanted commands and unauthorized configuration changes in its modification-threat model. This is a documented design threat, without an incident frequency. [SWT 3000 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/SWT%203000%20Teleprotection%20Remote%20Configuration%20-%20Siemens%202022.md)
- The digital-protection timing paper contrasts traditional local protection, which does not require an absolute time source, with networked schemes' dependencies. [Time synchronization study f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Time%20loss%20and%20protection%20blocking%20in%20digital%20substations%20-%20Shrestha%202021.md)
- NERC/ReliabilityFirst's undesired-blocking incident involved a tapped transformer's breaker interlock preventing carrier stop. Initially proper component tests missed the operating-sequence interaction. [NERC blocking f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Transmission%20Relaying%20Undesired%20Blocking%20-%20NERC%202013.md)
- The adaptive-PV-protection project sends optimized settings files back to SEL 751/351S relays, establishing a project-described configuration path. [Adaptive protection report f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Sandia%20adaptive%20protection%20-%20Relay%20writes%20HIL%20trips%20and%20field%20fault%20monitoring%202024.md)

### Power, final actuation and safe rundown

| Evidence | Established mechanism or event | Evidence boundary |
|---|---|---|
| NERC rationale for TPL-001-5 | One lost DC supply can disable all local and backup protection; a charger does not replace a redundant battery supply. Control-circuit failure can also block breaker-failure initiation. | Engineering rationale, not a present compliance census. The rationale says the standard does not mandate universal redundancy and distinguishes backup from redundant protection. Its summary of a 2009 advisory is secondary; that advisory remains unread. [NERC DC rationale f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Project%202015-10%20Technical%20Rationale%20for%20TPL-001-5.md) |
| Callide C4, May 2021 | Court-recorded agreed facts describe loss of DC protection, operation without lubrication/cooling, shaft failure at nine locations and destruction of generator and transformer. Damage-related unavailability extended to approximately May 1, 2023; subsequent outage had other causes. | Actual non-cyber incident, not an overspeed attack or intervention test. Including safe rundown in a cyber-independent layer is Library inference. [Callide f1–f2, v1; Key numbers; Methods and limits](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Australian%20Energy%20Regulator%20v%20Callide%20Power%20Trading%20-%20FCA%2032%202025.md)|
| Reclamation hydro operations guidance | Electronic-governor failure can apply brakes without the thrust pump; slow-speed rundown can leave inadequate thrust-bearing oil film. | Identifies additional safe-stop dependencies. It does not establish hostile reachability or the design of every site's brake permissives. [Reclamation f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/FIST%201-2%20-%20Conduct%20of%20Power%20Operations.md) |
| INL Baltavia CCE teaching case | Proposes battery-management network isolation, hardwired I/O, independent monitoring and AC supply upstream of controllable switches. | Explicit fiction with altered equipment features and hypothesized battery-cell harm. It supplies design prompts, not a documented Ukrainian event, commercial-controller exploit or validated protective installation. [Baltavia f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/CCE%20Case%20Study%20-%20Baltavia%20Substation%20Power%20Outage.md) |

- HindlePower's 2025 charger manual documents writable voltage, current-limit and shutdown-related settings through SCADA interfaces. This establishes configurable DC-support functions, without showing that a particular write disables installed tripping, bypasses hardware protection or is reachable by an attacker. [HindlePower 2025 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/AT10.1%20AT30%20Charger%20Communications%20Module%20-%20HindlePower%202025.md)

- NERC/NPCC report unintended 345 kV circuit trips involving abnormal station DC and transient coupling, followed by charger/ground-detection replacement and added delays; later effectiveness is not verified. [NERC NPCC 2012 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DC%20Supply%20and%20AC%20Transients%20-%20NERC%20NPCC%202012.md)
- HindleHealth+ sends sensor data over charger-facing serial Modbus and supplies temperature used to adjust DC output; its unsupported Ethernet-master mode does not describe every charger interface. [HindlePower manual f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/HindleHealth%20Plus%20Battery%20Monitor%20-%20HindlePower%202026.md)
- The Sentry-6002NEMA manual describes Ethernet, a web interface and Modbus-TCP integration in a substation battery-monitoring system; the monitor is itself network-connected. [Sentry monitor f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Sentry-6002NEMA%20Battery%20Monitor%20-%20BatteryDAQ%202023.md)
- Reclamation's battery-maintenance manual notes that chargers have no inherent energy storage when station batteries are isolated, qualifying apparent supply redundancy. [Storage Battery Maintenance f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Storage%20Battery%20Maintenance%20and%20Principles%20-%20USBR%20FIST%203-6%202020.md)
- The DC-supplies standard requires online condition monitoring remotely visible through SCADA; a monitoring requirement does not demonstrate independent station-power survival. [DC Supplies standard f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Standard%20for%20DC%20Supplies%20-%20Energy%20Queensland%202023.md)
- NERC's alarm-set-point incident records declining DC after charger failure and an alarm at 109 V before intervention; alarm receipt alone was not a restoration endpoint. [NERC DC alarm f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Substation%20DC%20Voltage%20Alarm%20Set%20Points%20-%20NERC%202010.md)

- PREB's April 2025 blackout investigation finds primary, backup and breaker-failure trips depended on the same rodent-damaged cable. The regulator confirms corrective wiring/relay changes by September 2026, a later endpoint than April service restoration. [PREB f2–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Puerto%20Rico%20blackout%20-%20PREB%20final%20findings%20September%202026.md)

- Witkowski and colleagues’ unreviewed substation simulation has no real-infrastructure or industrial-message exchange. A +0.10 p.u. setpoint incident lasting 600 seconds puts nine buses outside the adopted band for 285 seconds; the first 60-second clean window begins 45 seconds after imposed incident termination. Backup regulation assumes its measurement/drive/setpoint path; Table 9 alarm/activation row alignment remains unchecked. [Substation backup regulation 2026 f1-f2; Summary and Methods](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Substation%20Backup%20Regulation%20-%20Simulated%20Recovery%20and%20Scope%20Limits.md)

## Views

No separate assessment is added beyond the attributed positions in Facts.

## Contradictions

Ordinary redundancy, diversity and cyber independence differ in their failure assumptions. Historical mixed-technology DCB timing problems concern opposite terminals of one scheme, rather than a comparison of complete parallel A/B channels.

## Key numbers

Figures retain their dates, populations and measured endpoints in Facts.

## Open questions

See [[Software-independent grid protection]] for existing linked intervention and knowledge questions; no new Q-note is asserted here.

## Gaps

- Contemporary asset-level qualification spanning inputs, settings authority, power, wiring, trip coils and safe-rundown services.
- Adversarial complete-channel tests, with blocked actuation, false trips, missed demands, reset and auxiliary loss separated.
- Installed prevalence and commissioning evidence; historical examples, standards and a configuration-tool disclosure do not supply a current census.

## Sources

- [Australian Energy Regulator v Callide Power Trading Pty Ltd (2025) FCA 32](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Australian%20Energy%20Regulator%20v%20Callide%20Power%20Trading%20-%20FCA%2032%202025.md) · tier 1 · report · 2025
- [CCE Case Study: Baltavia Substation Power Outage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/CCE%20Case%20Study%20-%20Baltavia%20Substation%20Power%20Outage.md) · tier 1 · report · 2020
- [CI Fortify – Advice for isolating vital systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/CI%20Fortify%20%E2%80%93%20Advice%20for%20isolating%20vital%20systems.md) · tier 1 · report · 2026
- [Facilities Instructions, Standards, and Techniques Volume 1-2: Conduct of Power Operations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/FIST%201-2%20-%20Conduct%20of%20Power%20Operations.md) · tier 1 · report · 2012
- [Project 2015-10 Technical Rationale for TPL-001-5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-12/Project%202015-10%20Technical%20Rationale%20for%20TPL-001-5.md) · tier 1 · report · 2018
- [Redundancy Considerations for Protective Relaying Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Redundancy%20Considerations%20for%20Protective%20Relaying%20Systems%20-%20PSRC%202010.md) · tier 1 · report · 2010
- [TPL-001-5.1 — Transmission System Planning Performance Requirements](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/TPL-001-5.1%20-%20Protection%20single%20points%20of%20failure.md) · tier 1 · standard · 2020
- [Time Synchronization in the Electric Power System](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Grid%20time%20synchronization%20functions%20and%20resilience%20-%20NASPI%202017.md) · tier 1 · report · 2017
- [Informe Final: April 16, 2025, Bluesky Total Blackout Event](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Puerto%20Rico%20blackout%20-%20PREB%20final%20findings%20September%202026.md) · tier 1 · report · 2026
- [Storage Battery Maintenance and Principles](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Storage%20Battery%20Maintenance%20and%20Principles%20-%20USBR%20FIST%203-6%202020.md) · tier 1 · report · 2020
- [Effects of Cybersecurity Incidents on Voltage Regulation in a 110/15 KV Substation and the Effectiveness of Local Backup Regulation](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Substation%20Backup%20Regulation%20-%20Simulated%20Recovery%20and%20Scope%20Limits.md) · tier 1 · paper · 2026
- [AT10.1 / AT30 Series Communications Module: Operating Instructions](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/AT10.1%20AT30%20Charger%20Communications%20Module%20-%20HindlePower%202025.md) · tier 2 · report · 2025
- [Backup considerations for line current differential protection](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Backup%20for%20Line%20Current%20Differential%20Protection%20-%20Hydro%20One%20SEL%202012.md) · tier 2 · paper · 2012
- [CCF Parameter Estimations, 2020 Update](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/CCF%20Parameter%20Estimations%20-%202020%20Update%20Revision%201.md) · tier 2 · report · 2022
- [Coordinating dissimilar line relays in a communications-assisted scheme](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Coordinating%20Dissimilar%20Line%20Relays%20-%20AEP%20SEL%202014.md) · tier 2 · paper · 2014
- [Mixing Relay Technologies in Directional Comparison Blocking Schemes](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Mixing%20Relay%20Technologies%20in%20Directional%20Comparison%20Blocking%20Schemes.md) · tier 2 · report · 2020
- [North American Study Finds Continuing Moderate Growth in Protective Relay Market with Commitment to Increasing Protection Coordination and Grid Security Practices](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Relay%20redundancy%20survey%20-%20Newton-Evans%202016.md) · tier 2 · post · 2016
- [Protection Design: Guidelines](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Protection%20Design%20-%20Western%20Power%202024.md) · tier 2 · report · 2024
- [UR IED & EnerVista UR Setup: vulnerabilities fixed in version 8.70](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/UR%20IED%20and%20EnerVista%20UR%20Setup%20vulnerabilities%20-%20GES-2025-005.md) · tier 2 · report · 2025
- [PRC-027-1 — Coordination of Protection Systems for Performance During Faults](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PRC-027-1%20-%20Protection%20settings%20coordination.md) · tier 3 · standard · 2015
- [DC Supply and AC Transients](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/DC%20Supply%20and%20AC%20Transients%20-%20NERC%20NPCC%202012.md) · tier 3 · report · 2012
- [Channel Performance Considerations for Ethernet Circuits Applied to Teleprotection](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Ethernet%20Circuits%20Applied%20to%20Teleprotection%20-%20IEEE%20PSRC%20H32%202020.md) · tier 2 · report · 2020
- [Effect of GPS Manipulation to Traditional and Next Generation Relay Protection](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GPS%20manipulation%20of%20differential%20and%20traveling%20wave%20relays%20-%20Burkes%20Webb.md) · tier 2 · paper
- [ATevo Series Battery Charger: HindleHealth+ (Smart Battery Shunt) Operating Instructions](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/HindleHealth%20Plus%20Battery%20Monitor%20-%20HindlePower%202026.md) · tier 2 · report · 2026
- [Leased Circuit Requirements Summary for Protective Relaying](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Leased%20Circuit%20Requirements%20for%20Protective%20Relaying%20-%20EPRI%202017.md) · tier 2 · report · 2017
- [Fallback algorithms for line current differential protection applied with asymmetrical channels upon the loss of time reference](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Line%20current%20differential%20fallback%20after%20timing%20loss%20-%20Kasztenny%202012.md) · tier 2 · paper · 2012
- [Phase Comparison Relay Protection Systems – Channel Delay](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Phase%20Comparison%20Channel%20Delay%20-%20NERC%202010.md) · tier 3 · report · 2010
- [Design, implementation, and evaluation of secure communication for line current differential protection systems over packet switched networks](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Secure%20Communication%20for%20Line%20Differential%20Protection%20-%20Aichhorn%202018.md) · tier 2 · paper · 2018
- [Sentry-6002NEMA Battery Monitoring System: Substation Edition V2, Installation and Service Manual](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Sentry-6002NEMA%20Battery%20Monitor%20-%20BatteryDAQ%202023.md) · tier 2 · report · 2023
- [Standard for DC Supplies](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Standard%20for%20DC%20Supplies%20-%20Energy%20Queensland%202023.md) · tier 2 · standard · 2023
- [Substation DC Voltage Alarm Set Points](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Substation%20DC%20Voltage%20Alarm%20Set%20Points%20-%20NERC%202010.md) · tier 3 · report · 2010
- [Smart Communication: SWT 3000 Teleprotection, Equipment Manual](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/SWT%203000%20Teleprotection%20Remote%20Configuration%20-%20Siemens%202022.md) · tier 2 · report · 2022
- [Understanding the Impacts of Time Synchronization and Network Issues on Protection in Digital Secondary Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Time%20loss%20and%20protection%20blocking%20in%20digital%20substations%20-%20Shrestha%202021.md) · tier 2 · paper · 2021
- [Transmission Relaying – Undesired Blocking](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Transmission%20Relaying%20Undesired%20Blocking%20-%20NERC%202013.md) · tier 3 · report · 2013
- [Adaptive Protection and Control for High Penetration PV and Grid Resilience (Final Technical Report)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Sandia%20adaptive%20protection%20-%20Relay%20writes%20HIL%20trips%20and%20field%20fault%20monitoring%202024.md) · tier 2 · report · 2024
