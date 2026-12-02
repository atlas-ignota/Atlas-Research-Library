---
type: source
kind: paper
title: "HoneyICS: A High-interaction Physics-aware Honeynet for Industrial Control Systems"
author: ["Lucchese, Marco","Lupia, Francesco","Merro, Massimo","Paci, Federica","Zannone, Nicola","Furfaro, Angelo"]
issued: 2023-08-29
publisher: "Proceedings of the 18th International Conference on Availability, Reliability and Security"
link: "http://dx.doi.org/10.1145/3600160.3604984"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
doi: "10.1145/3600160.3604984"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS honeypot realism and detection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# HoneyICS: A High-interaction Physics-aware Honeynet for Industrial Control Systems

**Provenance.** Parallel reader read TU Eindhoven's version-of-record [PDF](https://pure.tue.nl/ws/portalfiles/portal/345463170/3600160.3604984.pdf). Article page n is PDF page n+1. Its repository cover says "You may not further distribute the material"; no full text reproduced. `bib` (run 2026-10-12) lists a free version of record on the ACM Digital Library (https://dl.acm.org/doi/pdf/10.1145/3600160.3604984) under ACM's copyright policy, not an open licence, so the no-full-text decision stands.

**Who is behind it.** Verona, Calabria and Eindhoven researchers evaluate their own prototype. Lupia/Furfaro disclose EMPHAsis Evolution support through Calabria FESR-FSE.

## Facts

- The modeled architecture includes "physical plants connected to PLCs" (§1, article p.2). Implementation couples three OpenPLC controllers and Simulink water tanks (§4). As of 2023-08-29; original design. ^f1
- Shodan labeled "None of the four devices" as honeypots (§5.2.1, article p.8). Same date; original three-month deployment. ^f2

## Views

- Authors recommend interacting controllers and physics-aware simulation to elicit richer process attacks; confidence rests on demonstrated examples, not independent plant validation. ^v1

## Summary

Scripted experiments demonstrate tank overflow, inter-controller deadlock and dry-running pumps with falsified displays.

**Library assessment:** a coupled simulation gives actuator writes consequences across a shared state, which is materially stronger than static registers. It does not itself show equivalence to a real plant. Nmap device guesses and absence of a Shodan honeypot tag establish success against those particular checks; they leave recognition by capable attackers open. Three controller interactions can expose causal inconsistencies that an implementation must preserve under adversarial inputs.

## Key numbers

- Three controllers (§4); four exposed endpoints, three months (§5.2; Facts f1–f2).
- Nmap PLC guesses: 98–99% (§5.1.1, article p.6).

## Methods and limits

Creator-run attacks, scanner tests and public telemetry. No measured sensor-noise fidelity, real-plant accuracy, blinded recognition or AI attribution.
