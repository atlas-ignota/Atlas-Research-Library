---
type: topic
title: "ICS intrusion detection evaluation and deployment evidence"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-11-06
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# ICS intrusion detection evaluation and deployment evidence

**Scope.** Industrial anomaly-detection datasets, MITRE ICS evaluation methodology, alert context and field/programme deployment claims. [[Industrial compensating controls and exploit-rejection tests]] covers exploit rejection and traffic preservation; [[ICS vulnerability disclosure to deployed fix]] covers patch delivery.

**Read this first.** This topic organizes existing library source notes, preserving their reading, edition and attribution limits. It does not newly verify the underlying records.

## Overview

- **False-alarm claims can apply to selected channels.** Goldenberg and Wool report five of seven PLCs without a false alarm over 111 hours. [Modbus modeling f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Accurate%20modeling%20of%20Modbus%20TCP%20-%20Goldenberg%20and%20Wool%202013.md)
- **Visibility and analytic detection differ.** MITRE's metric includes telemetry as well as analytic detections; vendors participated as defenders. [MITRE context f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/MITRE%20ICS%20evaluation%20detection-context%20gaps%20-%20Alexander%202021.md) [MITRE release f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Inaugural%20ATT%26CK%20Evaluations%20for%20ICS%20Release%20-%20TRITON%202021.md)
- **Programme displays may mix real and simulated data.** INL's Neighborhood Keeper review explicitly says its platform contains simulated data. [INL review f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Neighborhood%20Keeper%20program%20review%20-%20INL%202021.md)

- **Regular-play and assisted OT completion are different evidence.** StealthCup's sole regular-play full-chain success is Team 2; Team 10 later reaches an OT flag after a credential hint. [StealthCup c1-20261105-ot-f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/StealthCup%20-%20Evasion-focused%20IDS%20benchmark.md)

- **One observed alert does not establish complete detection coverage.** The Dutch audit observes immediate detection in one joint water-structure test while direct SOC connectivity and the broader instant-detection objective remain incomplete. [Dutch water audit f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Dutch%20Critical%20Water%20Structures%20-%20Observed%20Detection%20and%20Coverage%20Limits.md)

## Facts

### Datasets and normal-operation discrimination

- Goldenberg and Wool report no false alarm for five of seven PLCs over 111 hours; benign averaging messages explain one channel's recurring extra frames. [Goldenberg and Wool f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Accurate%20modeling%20of%20Modbus%20TCP%20-%20Goldenberg%20and%20Wool%202013.md)
- The 2012 n-gram study characterizes thirty days of plant data with 96.08% duplicate Modbus payloads; that baseline is not a field attack-detection rate. [Hadziosmanovic et al. f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/N-Gram%20against%20the%20Machine%20-%20Binary%20protocol%20anomaly%20detection%202012.md)

- Hadžiosmanović and colleagues explicitly did not measure attack-detection rates because plant traces had no known attacks. Their stable-variable deviations of 0–0.6% count variables deviating at least once per batch, and one legitimate configuration write affected 60 variables; neither statistic is a packet false-positive or incident rate. [Hadžiosmanović et al. 2014 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Through%20the%20eye%20of%20the%20PLC%20-%20Semantic%20monitoring%202014.md)

- Caselli and colleagues report 237 unique alerts over more than two months at two institutions, without evidence of hostile activity. Their zero-false-positive label counts documentation mismatches and operator mistakes as valid alerts; real-attack recall was unmeasured. [Caselli et al. 2016 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Specification%20mining%20for%20intrusion%20detection%20-%20Caselli%202016.md)

### Evaluation methods, deployment and data provenance

- MITRE's 2021 ICS evaluation used vendors as defenders and guided interpretation of adversary actions, making the collaborative evaluation design explicit. [MITRE release f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Inaugural%20ATT%26CK%20Evaluations%20for%20ICS%20Release%20-%20TRITON%202021.md)
- MITRE defines visibility to include either analytic or telemetry detection; visibility totals must not be renamed analytic-alert success. [MITRE context f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/MITRE%20ICS%20evaluation%20detection-context%20gaps%20-%20Alexander%202021.md)
- Peterson reports Claroty scored on fifty rather than one hundred substeps because of different data sources, repeating MITRE results without independent reverification in the source note. [Peterson 2021 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Evaluating%20the%20ICS%20ATT%26CK%20Evaluations%20-%20Peterson%202021.md)
- Essence's final report states field testing at five electric utilities by its December 2016 grant end; this is deployment/test participation evidence. [Essence final report f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Essence%20utility%20monitoring%20final%20technical%20report%20-%20NRECA%202017.md)
- INL's Neighborhood Keeper review explicitly mixes simulated data, sample utility reports and anonymized programme data; displayed counts cannot all be treated as observed attacks. [INL review f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Neighborhood%20Keeper%20program%20review%20-%20INL%202021.md)

- Dragos's 2021 MITRE evaluation guide reports analytic coverage of 63/100 substeps versus visibility of 93/100, and discloses missed ICMP-threshold and direct SSH-command-and-control alerts. This is a participating vendor's account of one collaborative evaluation, with different participant denominators; telemetry presence is separate from analytic detection. [Dragos 2021 f2–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Understanding%20MITRE%20ICS%20evaluation%20results%20-%20Dragos%202021.md)

- Kern and colleagues report 11 of 32 exercised techniques unalerted across seven StealthCup configurations. The contest mixes IT and emulated OT; its false-positive ratio is the fraction of generated alerts judged benign, with incomplete timestamped attack ground truth. Team 2 alone completes the full IT/OT chain in regular play; Team 10's OT flag at 16:25 UTC follows an OT credential hint at 16:05. Assisted exploration is separate from a second independent full-chain success or production OT success rate. [Kern et al. 2026 f1-f2, v1; c1-20261105-ot-f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/StealthCup%20-%20Evasion-focused%20IDS%20benchmark.md)

- The Dutch Court of Audit reports a joint ethical-hacking test at one critical water structure: physical/control-room access was gained, but an on-site laptop connection was immediately detected. It supplies neither quantified latency nor a containment outcome. Around 60% of identified measures were implemented by early 2018, yet incomplete SOC connectivity meant the end-2017 instant-detection objective remained unmet by autumn 2018. The minister planned action, without a completed corrective retest. [Dutch water-structures audit 2019 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Dutch%20Critical%20Water%20Structures%20-%20Observed%20Detection%20and%20Coverage%20Limits.md)

## Views

## Contradictions

The evidence retains its separate populations, endpoints and source status; no pooled estimate is supplied.

## Key numbers

Numbers remain attached to their source, date and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

- Selected benign-channel results, collaborative attack evaluations and programme displays do not establish one transferable field attack-detection rate.

## Sources
- [Inaugural ATT&CK Evaluations for ICS Release: TRITON](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Inaugural%20ATT%26CK%20Evaluations%20for%20ICS%20Release%20-%20TRITON%202021.md) · tier 1 · post · 2021
- [Highlighting the Importance of Detection Context using the ATT&CK Evaluations for ICS Results](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/MITRE%20ICS%20evaluation%20detection-context%20gaps%20-%20Alexander%202021.md) · tier 1 · post · 2021
- [Cyber security of critical water structures not watertight](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Dutch%20Critical%20Water%20Structures%20-%20Observed%20Detection%20and%20Coverage%20Limits.md) · tier 1 · article · 2019

- [Accurate modeling of Modbus/TCP for intrusion detection in SCADA systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Accurate%20modeling%20of%20Modbus%20TCP%20-%20Goldenberg%20and%20Wool%202013.md) · tier 2 · paper · 2013
- [Energy Sector Security through a System for Intelligent, Learning Network Configuration Monitoring and Management (“Essence”)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Essence%20utility%20monitoring%20final%20technical%20report%20-%20NRECA%202017.md) · tier 2 · report · 2017
- [Evaluating The ICS ATT&CK Evaluations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Evaluating%20the%20ICS%20ATT%26CK%20Evaluations%20-%20Peterson%202021.md) · tier 2 · post · 2021
- [N-Gram against the Machine: On the Feasibility of the N-Gram Network Analysis for Binary Protocols](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/N-Gram%20against%20the%20Machine%20-%20Binary%20protocol%20anomaly%20detection%202012.md) · tier 2 · paper · 2012
- [Neighborhood Keeper Program Review](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Neighborhood%20Keeper%20program%20review%20-%20INL%202021.md) · tier 2 · report · 2021
- [Specification Mining for Intrusion Detection in Networked Control Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Specification%20mining%20for%20intrusion%20detection%20-%20Caselli%202016.md) · tier 2 · paper · 2016
- [StealthCup: Realistic, Multi-Stage, Evasion-Focused CTF for Benchmarking IDS](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/StealthCup%20-%20Evasion-focused%20IDS%20benchmark.md) · tier 2 · paper · 2026
- [Through the eye of the PLC: Semantic Security Monitoring for Industrial Processes](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Through%20the%20eye%20of%20the%20PLC%20-%20Semantic%20monitoring%202014.md) · tier 2 · paper · 2014
- [A Guide to Understanding the 2021 MITRE Engenuity ATT&CK Evaluations for ICS](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Understanding%20MITRE%20ICS%20evaluation%20results%20-%20Dragos%202021.md) · tier 2 · report · 2021