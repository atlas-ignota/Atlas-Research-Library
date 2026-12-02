---
type: source
kind: paper
title: "Practical Applications of AC Relaying and Industry Standards with HVDC Converter Stations: Interfacing, Coordination, and Limitations"
author: ["Podbesek, Michael"]
publisher: "Western Protective Relay Conference archive"
link: "https://wprcarchives.org/wp-content/uploads/2024/03/Podbesek_Michael_Practical-Applications-of-AC-Relaying-and-Industry-Standards-with-HVDC-Converter-Stations-Interfacing-Coordination-and-Limitations_20231012.pdf"
tier: 1
bib: page
accessed: 2026-10-14
areas: ["Cyber and infrastructure resilience"]
topics: ["HVDC and inverter protection under compromised control"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# AC relaying interfaces with HVDC converter stations

**Provenance.** Engineering paper in the conference's public archive, found by searching HVDC hardwired trip interfaces. Read the 15-page PDF, including Sections 2.2, 3, 4 and 5.2.1. The archive filename identifies 20231012; the paper itself has no explicit publication date, so issued is omitted. Full text: AC relaying interfaces with HVDC converter stations - Podbesek - Full text.

**Who is behind it.** Michael Podbesek is identified as a professional engineer and senior engineer at POWER Engineers. This is practitioner guidance on integrating vendor HVDC systems with utility AC protection. It is not a fleet survey or hostile-firmware test; specific suppliers and installed projects are largely unnamed. No funding disclosure was located.

## Facts

- The described HVDC protection computers have operating states that include being off: "Protections: active, off, test" (Section 3, p.9). As read 2026-10-14; original practitioner description, not proof that these states are remotely selectable in every installation. ^f1
- The A/B architecture does not put every protective function outside the control software: "certain protections can reside within the control system" (Section 3, p.9). As read 2026-10-14; original architectural account. Separate A/B functions and redundancy therefore do not establish independence from compromised control code. ^f2
- Blocking half-bridge converter valves does not clear a DC fault: "fault current will continue to flow" (Section 2.2.2, p.3; required AC breaker action on p.4). As read 2026-10-14; technical explanation supported by circuit figures, not a measured cyber incident. Earlier energization discussion cites [Li's precharge paper](https://ieeexplore.ieee.org/document/6846354), not separately read here. ^f3
- The paper describes an optional final trip element, "a physical dropout relay" (Section 5.2.1, p.14), for simultaneous loss of HVDC systems; the output may instead be incorporated into AC system relays. As read 2026-10-14; original design option, not evidence of universal installation or complete trip-chain independence. ^f4

## Views

- Podbesek recommends defining the AC/HVDC protection interface at a dedicated AC breaker and documenting power, trip paths, interlocks, lockouts and resets (Sections 2.2–2.3 and 5.1, pp.4–5,12). Reasoning: the converter, charging resistor and protection computers require coordinated sequences that conventional AC schemes can disrupt. No numerical confidence is given. ^v1
- Podbesek proposes external AC overcurrent protection as final backup and cautions that adding trip circuits requires careful supervision and DC-supply design (Sections 2.2.3 and 5.2.1, pp.4,14). This is design guidance, not validation against arbitrary malicious firmware. ^v2

## Summary

The useful distinction is between the normal HVDC control/protection architecture and an additional independent trip channel. The paper describes highly integrated digital A/B systems. A controller can fail and hand over to its standby without loss of power; the protection computers can also fail independently. Some protection functions nevertheless belong to the control system, and the protection system sends commands through controls to block valves or sequence switchyard equipment. Redundancy against ordinary failures does not by itself establish survival when both systems execute malicious software.

The paper also explicitly lists protection off and test states. That establishes that protection activity is a system state rather than an immutable property of the station. It leaves unanswered who can select these states, which interfaces expose them, and which remaining supervision prevents unsafe combinations.

A fail-off valve is a valuable local property, but its scope depends on converter topology. Half-bridge MMC diodes can continue feeding a DC fault after the controlled switches block. An AC breaker must clear the fault in the architecture described. Assessing software independence consequently requires following the actual breaker trip, power supply, interposing relays, lockout and reset path.

The optional physical dropout relay is a concrete lead for an independent channel, especially if it directly trips the breaker. A signal passed into another programmable relay is a different design. The paper does not establish how commonly either is installed, whether a controller can keep the supervision signal falsely healthy, or whether a separate analog channel detects dangerous behavior while computers remain active.

## Key numbers

- Two A/B systems, with cross-operation of control and protection possible (Section 3, p.9; f1–f2). This is an architectural description, not an installed population count.
- No measured coverage fraction, hostile-firmware survival rate or retrofit cost is supplied.

## Methods and limits

Engineering explanation and circuit diagrams; representative VSC arrangements, not named-plant commissioning results. The optional dropout relay principally addresses loss of computers, power or critical communications. A controller that stays powered while issuing unsafe commands presents a different case. Protection off/test states are documented, but their access controls and remote reachability are not.
