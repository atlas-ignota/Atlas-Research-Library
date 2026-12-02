---
type: source
kind: paper
title: "Athena: An Autonomous Open-Hardware Tracked Rescue Robot Platform"
author: ["Fabian, Stefan","Schmidt, Aljoscha","Süß, Jonas","Dishant","Oza, Aum","von Stryk, Oskar"]
issued: 2025-10-29
publisher: "2025 IEEE International Symposium on Safety Security Rescue Robotics (SSRR)"
link: "http://dx.doi.org/10.1109/ssrr68451.2025.11391264"
doi: "10.1109/ssrr68451.2025.11391264"
arxiv: "2602.19898"
accessed: 2026-10-13
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "codex-1 (imported from dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Athena: An Autonomous Open-Hardware Tracked Rescue Robot Platform

**Provenance.** Imported from dot. A parallel Codex reader checked two quotations and architecture/evaluation in [arXiv v1](https://arxiv.org/html/2602.19898v1); I reviewed its extraction and draft. Both identifiers were verified with bib. Frontmatter uses the October 2025 conference edition; the checked arXiv upload is February 2026. Hardware/code were not independently tested.

**Who is behind it.** TU Darmstadt/Team Hector developers with Hesse LOEWE/emergenCITY and BMBF DRZ/RIG funding. This is developer hardware testing rather than independent safety certification.

## Facts

- If all stop-channel connections receive no data for 300 ms, the design "automatically defaults to activate as a fail-safe" (§V-D). As of the February 2026 arXiv upload of the 2025 paper; original watchdog design claim. ^f1
- Tests toggle the state "one thousand times" per scenario across five link conditions (§VI-B). As of the February 2026 arXiv upload; original electrical-state timing protocol, not one thousand mechanical-stop trials. ^f2

## Views

- Fabian and coauthors describe reliable experimental operation of a separate motor-power stop architecture. Importer assessment: electrical-state tests do not establish certified emergency-stop reliability, mechanical stopping distance or loaded-manipulator safety. No quantified deployment safety-integrity level is established. ^v1

## Summary

Athena is an open-hardware tracked rescue platform with an emergency-stop architecture separated from its primary computing system. Multiple communication channels carry stop-state information, and a watchdog activates a stop after prolonged silence. Local wired buttons provide an additional path that avoids dependence on correct operation of the motor-power microcontroller.

The timing evaluation is narrower than an end-to-end stopping test. It measures re-enabling power after a state change. The authors deliberately choose that direction to avoid voltage-dissipation and timeout effects, which are precisely factors relevant to deactivation after communication loss. The maximum LoRa-only result therefore cannot be treated as a mechanical stopping time or combined with the watchdog threshold as a validated total latency.

The platform is useful as a concrete engineering example of local fail-safe behavior and redundant communication. Its reported tests support the electrical-state behavior under the tested link conditions. They do not establish what happens under every controller fault, adverse mechanical load or loss of traction.

The paper helps specify the components and endpoints that a lost-cloud safety evaluation should measure. A certification claim would additionally need independent fault injection, stopping-time/distance distributions and evidence that removing power leaves all parts of the robot in a safe state.

## Key numbers

- 300 ms silence threshold: §V-D; Fact 1.
- 1,000 toggles per scenario, five link conditions: §VI-B; Fact 2.
- LoRa-only maximum 268 ms: Table II; interval ends at restored power, not mechanical stopping.

## Methods and limits

Electrical-state timing deliberately excludes shutdown voltage-decay/watchdog effects. No independent fault-injection audit, stopping-distance distribution or safety-integrity certification was established.

## Versions of this work

[IEEE SSRR edition](https://doi.org/10.1109/ssrr68451.2025.11391264), issued October 29, 2025; [arXiv upload](https://arxiv.org/abs/2602.19898), issued February 23, 2026. One source record, with distinct edition dates.
