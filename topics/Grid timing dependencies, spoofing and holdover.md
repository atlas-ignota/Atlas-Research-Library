---
type: topic
title: "Grid timing dependencies, spoofing and holdover"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Grid timing dependencies, spoofing and holdover

**Scope.** Grid use of GPS/PNT, clock maintenance, spoofed phasor inputs, downstream protective effects and loss-of-reference endurance. [[Shared infrastructure suppliers and fallback capacity]] covers broader shared suppliers; [[Grid protection redundancy and common-cause dependencies]] covers complete protection channels.

**Read this first.** This organizes existing library reading notes; their edition, reading and attribution limits apply. This pass does not newly verify the primary publications.

## Overview

- **PNT resilience is application-specific.** DHS/CISA excludes downstream systems from its equipment framework and calls for use-case-specific continuity. [DHS framework f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Resilient%20PNT%20conformance%20framework%20-%20DHS%20version%202%202022.md) [DHS practices f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Resilient%20PNT%20best%20practices%20and%20use-specific%20holdover%20-%20DHS%202024.md)
- **Laboratory effects depend on receiver and application.** Kim's twelve-hour spoofing trial activated no protection; Almas' different HIL scheme false-tripped at its specified error. [Kim et al. f2–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Revisiting%20GPS%20spoofing%20-%20Receiver%20limits%20and%20WAMS%20tests%202025.md) [Almas et al. f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/WAMPAC%20time%20spoofing%20and%20PMU%20holdover%20tests%20-%20Almas%202018.md)
- **Installed redundancy can fail through maintenance and change procedures.** NERC's clock-replacement incident lost SCADA/EMS on day four, with a proposed future oscillator design distinct from implemented recovery. [NERC f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/SCADA%20EMS%20loss%20from%20GPS%20clock%20replacement%20-%20NERC%202025.md)

## Facts

- The 2012 PMU study reports successful cable-only and over-the-air spoofing of phase measurements in its tested setup. [PMU vulnerability study f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/PMU%20vulnerability%20to%20GPS%20spoofing%20-%20Shepard%20Humphreys%20Fansler%202012.md)
- DHS/CISA's best-practices document makes accuracy, continuity, availability, integrity and holdover duration specific to the use case; it sets no universal number of outage hours. [DHS PNT practices f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Resilient%20PNT%20best%20practices%20and%20use-specific%20holdover%20-%20DHS%202024.md)
- DHS/CISA's conformance framework supports voluntary standards and excludes downstream consuming systems. A conforming clock alone does not validate the protection it feeds. [DHS PNT framework f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Resilient%20PNT%20conformance%20framework%20-%20DHS%20version%202%202022.md)
- EPRI reports a ComEd clock-conflict episode that disabled differential protection and took several days to diagnose. The roadmap supplies no event date or underlying logs. [EPRI roadmap f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Resilient%20timing%20roadmap%20and%20utility%20survey%20-%20EPRI%202020.md)
- Kim and colleagues' 2025 HIL test induced 500 μs time displacement and 10.8° phase shift over twelve hours; no control/protection mechanisms were activated. Its >70-hour projection is separate from the measured endpoint. [Kim et al. f2–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Revisiting%20GPS%20spoofing%20-%20Receiver%20limits%20and%20WAMS%20tests%202025.md)
- NERC's anonymized clock-failure lesson records day-four loss of SCADA/EMS after forced migration to a replacement clock reporting a 2004 date. Recovery used an alternate server time source; the proposed oscillator design was not yet implemented. [NERC clock lesson f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/SCADA%20EMS%20loss%20from%20GPS%20clock%20replacement%20-%20NERC%202025.md)
- Almas and colleagues' HIL anti-islanding scheme false-trips above 448.48 μs error; four tested PMUs crossed the 1% vector-error phase criterion within twenty-four minutes of timing disconnection. These are application/device-specific results. [Almas et al. f1, f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/WAMPAC%20time%20spoofing%20and%20PMU%20holdover%20tests%20-%20Almas%202018.md)

- Zhang and colleagues' 2012-preprint/2013-journal study uses equations and numerical simulations: corrupted timing can produce a false fault alarm and up to 180 km location error on a modeled 400 km line. It does not demonstrate operation of a commercial breaker or installed protective scheme. [Zhang et al. 2013 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Time%20synchronization%20attack%20impact%20and%20analysis%20-%20Zhang%202013.md)

- Cisco's Marshall reports Ukrenergo describing unreliable GPS timing in February 2023 and PMUs stopping upstream data during hours-long outages. He says modified switch/holdover software reached Ukraine by December, without installation counts or error-versus-duration tests; the account does not establish protective trips or avoided-outage totals. [Marshall 2023 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Ukrainian%20PMU%20GPS%20jamming%20and%20timing%20workaround%20-%20Cisco%20PowerUp%202023.md)

## Views

## Contradictions

## Key numbers

Numbers remain attached to their dated source and population above.

## Open questions

No dedicated existing Q-note was identified in this organizing pass.

## Gaps

No representative fleet distribution of downstream tolerance or tested holdover under jamming/spoofing is established. Laboratory monitoring errors, false trips and field failures retain their separate endpoints.

## Sources
- [Best Practices for Resilient PNT Supporting Critical Infrastructure](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Resilient%20PNT%20best%20practices%20and%20use-specific%20holdover%20-%20DHS%202024.md) · tier 1 · report · 2024
- [Resilient Positioning, Navigation, and Timing (PNT) Conformance Framework](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Resilient%20PNT%20conformance%20framework%20-%20DHS%20version%202%202022.md) · tier 1 · report · 2022

- [Evaluation of the vulnerability of phasor measurement units to GPS spoofing attacks](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/PMU%20vulnerability%20to%20GPS%20spoofing%20-%20Shepard%20Humphreys%20Fansler%202012.md) · tier 2 · paper · 2012
- [Roadmap for Resilient Positioning, Navigation and Timing (PNT) for the Electricity Subsector](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Resilient%20timing%20roadmap%20and%20utility%20survey%20-%20EPRI%202020.md) · tier 2 · report · 2020
- [Revisiting GPS Spoofing in Phasor Measurement: Real-World Exploitation and Practical Detection in Power Grids](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Revisiting%20GPS%20spoofing%20-%20Receiver%20limits%20and%20WAMS%20tests%202025.md) · tier 2 · paper · 2025
- [Loss of SCADA/EMS Monitoring and Control – GPS Clock Failure](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/SCADA%20EMS%20loss%20from%20GPS%20clock%20replacement%20-%20NERC%202025.md) · tier 2 · report · 2025
- [Vulnerability of Synchrophasor-Based WAMPAC Applications’ to Time Synchronization Spoofing](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/WAMPAC%20time%20spoofing%20and%20PMU%20holdover%20tests%20-%20Almas%202018.md) · tier 2 · paper · 2018
- [Time Synchronization Attack in Smart Grid: Impact and Analysis](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Time%20synchronization%20attack%20impact%20and%20analysis%20-%20Zhang%202013.md) · tier 2 · paper · 2013
- [Project PowerUp – Helping to keep the lights on in Ukraine in the face of electronic warfare](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Ukrainian%20PMU%20GPS%20jamming%20and%20timing%20workaround%20-%20Cisco%20PowerUp%202023.md) · tier 2 · post · 2023