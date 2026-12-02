---
type: source
kind: paper
title: "MaDIoT 2.0: Modern High-Wattage IoT Botnet Attacks and Defenses"
author: ["Shekari, Tohid","Cardenas, Alvaro A.","Beyah, Raheem"]
issued: 2022
publisher: "USENIX Association; 31st USENIX Security Symposium, pp. 3539–3556"
link: "https://www.usenix.org/conference/usenixsecurity22/presentation/shekari"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# MaDIoT 2.0: Modern High-Wattage IoT Botnet Attacks and Defenses

**Provenance.** Read [USENIX PDF](https://www.usenix.org/system/files/sec22-shekari.pdf), §§3 and 5, including metric definitions and limitations. Metadata from the conference page.

**Who is behind it.** Georgia Tech and UC Santa Cruz security/power-system researchers. Original simulation work; authors propose and grade their own attack-selection method.

## Facts

- The principal benchmark is IEEE 39-bus, with 6,097.1 MW active base load. The initial fleet is 150,000 bots, "each of which can consume 3 kW" (§§5.1–5.2, printed pp.3545–3546). Original assumed experiment, 2022, not a measured New England fleet. ^f1
- A selected scenario ends in voltage collapse "almost ten seconds after the attack" (§5.2, p.3548). Original modeled response, 2022; no hardware damage measured. ^f2
- The smaller IEEE 9-bus comparison gives 0%, 0%, 61% and 93% "F-1 scores" (§5.2, p.3547). Original classifier evaluation, 2022; these are not unconditional blackout probabilities. ^f3

## Views

- Shekari, Cardenas and Beyah argue that knowledge of changing grid conditions and geographically selective demand changes can defeat protections that handle uniformly spread shocks. Confidence comes from numerical cases and sensitivity studies, not observed grid attacks. ^v1

## Summary

The study preserves the earlier reassuring result for indiscriminate attacks, then asks whether an adversary can concentrate control where the grid is weakest. It models governors, excitation, automatic generation control, multiple protection schemes and dynamic loads in PowerFactory. The main result is that adversarial selection can matter more than total fleet size.

This motivates limiting the electrical authority of each shared service and testing adverse spatial concentrations. A national count of smart devices is insufficient: location, actual connected load, control rights and the operating point determine exposure. A common cloud provider can create correlated authority even when individual customers are scattered.

Read the performance numbers carefully. The paper often labels its result success rate while discussing F1, which combines precision and recall of attack recommendations. A high F1 does not imply that a random attack at a random time will black out a real grid. The nine- and thirty-nine-bus cases are benchmarks, and the already-compromised fleet is an assumption. Together with [[Cybersecurity for Electric Vehicle Charging Infrastructure - SAND2022-9315]], the work supports case-specific consequence modeling rather than a universal bot-count rule.

## Key numbers

- Initial fleet ceiling: 150,000 × 3 kW = 450 MW if all activated; calculation from f1. Selective scenarios use subsets.
- 93% is the smaller benchmark's F1, f3.
- Voltage-collapse time: f2.

## Methods and limits

Assumed fleet acquisition and grid knowledge; modeled latency and parameter uncertainty. Benchmark behavior does not establish current interconnection vulnerability, restoration duration or permanent damage.
