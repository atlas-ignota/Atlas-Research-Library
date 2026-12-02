---
type: topic
title: "HVDC and inverter protection under compromised control"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-16
written-by: "gpt-6 (Codex)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# HVDC and inverter protection under compromised control

**Scope.** HVDC control/protection architecture, intrinsic thyristor behavior, local gate-driver shutdown and configurable inverter stopping. Neighbouring [[Software-independent grid protection]] considers complete protective channels and their operating dependencies.

## Overview

- **Podbesek and Hitachi describe computer-based HVDC protection functions.** A/B redundancy or a control/protection product label does not itself establish independence from hostile control code. [Practical Applications of AC Relaying and Industry Standards with HVDC Converter Stations: Interfacing, Coordination, and Limitations f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/AC%20relaying%20interfaces%20with%20HVDC%20converter%20stations%20-%20Podbesek.md) [MACH™ control and protection system f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/MACH%20control%20and%20protection%20system%20-%20Hitachi%20Energy.md)
- **Infineon and TI document different local component actions.** Intrinsic thyristor break-over turns a device on; UCC21750 fault handling initiates latched soft turn-off. These are component claims. [Infineon® LTT prime disc f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/LTT%20prime%20disc%20self-protection%20-%20Infineon.md) [UCC21750 10-A Source/Sink Reinforced Isolated Single Channel Gate Driver for SiC/IGBT with Active Protection, Isolated Analog Sensing and High-CMTI f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/UCC21750%20local%20DESAT%20trip%20and%20reset%20behavior%20-%20TI.md)
- **SMA's remote shutdown depends on configuration and stated timing.** The cited manual specifies approximately six seconds and an enabling parameter; this does not establish online malicious reconfiguration or a whole-fleet failure rate. [Operating Manual: SUNNY CENTRAL 500CP-US/CA / 500CP-US/CA 600V / 630CP-US/CA / 720CP-US/CA / 750CP-US/CA / 800CP-US/CA / 850CP-US/CA / 900CP-US/CA f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Sunny%20Central%20CP-US-CA%20protective%20settings%20and%20shutdown%20inputs.md)

## Facts

### Demonstrated constraints are narrower than complete equipment protection

- ABB’s public CARDS reporting wrapper describes defending HVDC relay action from remotely controlled bit commands; it does not show defeat of every local semiconductor protection or destruction of energized equipment. [Cyber Attack Resilient HVDC System (CARDS) (Final Scientific/Technical Report) f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Cyber%20Attack%20Resilient%20HVDC%20System%20-%20CARDS%20final%20report.md)

- Infineon describes intrinsic break-over protection implemented through silicon junction curvature, where sufficient forward voltage triggers the thyristor; protective turn-on differs from an independent shutdown channel. [Infineon® LTT prime disc f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/LTT%20prime%20disc%20self-protection%20-%20Infineon.md)

- TI specifies that a detected UCC21750 fault initiates local soft turn-off and remains latched until reset, with reset ignored during the mute interval; this is component behavior rather than whole-inverter protection evidence. [UCC21750 10-A Source/Sink Reinforced Isolated Single Channel Gate Driver for SiC/IGBT with Active Protection, Isolated Analog Sensing and High-CMTI f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/UCC21750%20local%20DESAT%20trip%20and%20reset%20behavior%20-%20TI.md)

### Redundancy, diversity and coordinated application

- Podbesek describes some HVDC protective functions residing in the control system; an A/B architecture therefore does not by itself establish independence from compromised control code. [Practical Applications of AC Relaying and Industry Standards with HVDC Converter Stations: Interfacing, Coordination, and Limitations f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/AC%20relaying%20interfaces%20with%20HVDC%20converter%20stations%20-%20Podbesek.md)

- Hitachi describes MACH HVDC control and protection as fully computerized, using computers, microcontrollers and DSPs; the product description does not establish access to every local hardware protection path. [MACH™ control and protection system f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/MACH%20control%20and%20protection%20system%20-%20Hitachi%20Energy.md)

### Power, final actuation and safe rundown

- SMA’s version 5.2 manual specifies approximately six seconds for wire-break-safe remote shutdown and requires its enabling parameter to be On; configuration occurs in Stop state, without establishing that it can be changed during operation. [Operating Manual: SUNNY CENTRAL 500CP-US/CA / 500CP-US/CA 600V / 630CP-US/CA / 720CP-US/CA / 750CP-US/CA / 800CP-US/CA / 850CP-US/CA / 900CP-US/CA f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Sunny%20Central%20CP-US-CA%20protective%20settings%20and%20shutdown%20inputs.md)

## Views

- Presekal et al. identify protection-system security as underexplored and recommend tests of compromised measurements and trip signals. Their threat assessment is prospective. [Cyber Security of HVDC Systems: A Review of Cyber Threats, Defense, and Testbeds v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Cyber%20Security%20of%20HVDC%20Systems%20-%20Presekal%20review.md)

## Contradictions

The sources describe separate mechanisms and equipment boundaries. Intrinsic protective turn-on, configurable shutdown, independent fault isolation and complete equipment survival are different endpoints. [Infineon® LTT prime disc f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/LTT%20prime%20disc%20self-protection%20-%20Infineon.md) [Operating Manual: SUNNY CENTRAL 500CP-US/CA / 500CP-US/CA 600V / 630CP-US/CA / 720CP-US/CA / 750CP-US/CA / 800CP-US/CA / 850CP-US/CA / 900CP-US/CA f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Sunny%20Central%20CP-US-CA%20protective%20settings%20and%20shutdown%20inputs.md) [UCC21750 10-A Source/Sink Reinforced Isolated Single Channel Gate Driver for SiC/IGBT with Active Protection, Isolated Analog Sensing and High-CMTI f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/UCC21750%20local%20DESAT%20trip%20and%20reset%20behavior%20-%20TI.md)

## Key numbers

Numbers remain attached to the relevant study and denominator in Facts.

## Open questions

No existing Q-note was identified for this narrower subject in the question-filename search. See the linked neighbouring topics for related questions.

## Gaps

A complete energized protection-channel test under a hostile controller, authorized reset behavior, operating configuration inventories and field failure-on-demand rates are not supplied by these passages.

## Sources

- [Operating Manual: SUNNY CENTRAL 500CP-US/CA / 500CP-US/CA 600V / 630CP-US/CA / 720CP-US/CA / 750CP-US/CA / 800CP-US/CA / 850CP-US/CA / 900CP-US/CA](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Sunny%20Central%20CP-US-CA%20protective%20settings%20and%20shutdown%20inputs.md) · tier 1 · report · undated
- [Practical Applications of AC Relaying and Industry Standards with HVDC Converter Stations: Interfacing, Coordination, and Limitations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/AC%20relaying%20interfaces%20with%20HVDC%20converter%20stations%20-%20Podbesek.md) · tier 1 · paper · undated
- [Cyber Attack Resilient HVDC System (CARDS) (Final Scientific/Technical Report)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Cyber%20Attack%20Resilient%20HVDC%20System%20-%20CARDS%20final%20report.md) · tier 2 · report · 2019
- [Cyber Security of HVDC Systems: A Review of Cyber Threats, Defense, and Testbeds](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/Cyber%20Security%20of%20HVDC%20Systems%20-%20Presekal%20review.md) · tier 2 · paper · 2024
- [Infineon® LTT prime disc](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/LTT%20prime%20disc%20self-protection%20-%20Infineon.md) · tier 2 · webpage · undated
- [UCC21750 10-A Source/Sink Reinforced Isolated Single Channel Gate Driver for SiC/IGBT with Active Protection, Isolated Analog Sensing and High-CMTI](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/UCC21750%20local%20DESAT%20trip%20and%20reset%20behavior%20-%20TI.md) · tier 2 · report · 2023
- [MACH™ control and protection system](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-14/MACH%20control%20and%20protection%20system%20-%20Hitachi%20Energy.md) · tier 3 · webpage · undated

