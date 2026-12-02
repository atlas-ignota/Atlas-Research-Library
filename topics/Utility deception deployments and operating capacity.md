---
type: topic
title: "Utility deception deployments and operating capacity"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Utility deception deployments and operating capacity

**Scope.** Named utility deception projects, commercial protocol coverage, sensor feeds, commissioning and funding records, staffing and continuity. [[ICS honeypot realism and detection]] covers technical fidelity, decoy recognition and actor classification; [[Detecting and deceiving AI agents]] covers the wider agent observatory. Commercial availability, research funding and monitored traffic remain separate from validated early warning in a real plant.

**Read this first.** This organizes the library’s source-note readings and preserves their edition, attribution and verification limits. Original publications and experiments were not independently rechecked in this organizer pass.

## Overview

- **EPRI’s 2019 vendor interviews included utility installations confined to IT and judged OT offerings unproven in that period.** [Electric Power Research Institute 2019 f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Deception%20Technology%20-%20Emerging%20Cyber%20Security%20Technology%20for%20Utilities.md)
- **Fortinet documents commercial OT decoy protocol support, without an operator-outcome or accuracy denominator.** [Fortinet undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FortiDeceptor%20decoys%20-%20OT%20protocol%20support%20in%20version%205.2.2.md)
- **Shadowserver already supplies an operational feed of scanning against ICS honeypots, with explicit cautions about benign and non-ICS activity.** [The Shadowserver Foundation undated f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Honeypot%20ICS%20Scanner%20Events%20Report%20-%20Shadowserver.md)
- **The SGU/APNIC project reports a $150,000 grant; that is an award amount rather than annual operating cost.** [Swiss German University 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Intelligent%20Honeynet%20Threat%20Sharing%20Platform%20-%20APNIC%20grantee%20report.md)
- **Hungary’s energy E-ISAC account describes sensors operating since 2018, distinct from the US electricity E-ISAC.** [Krasznay 2021 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Possibilities%20and%20Limitations%20of%20Cyber%20Threat%20Intelligence%20in%20Energy%20Systems.md)
- **A named utility pilot and a later vendor-reported engagement are documented.** Red Eléctrica reports a 2021 pilot; CounterCraft later reports an alert within two weeks of an undated deployment, without establishing continuous operation between publications. [Red Eléctrica Corporación undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Red%20Electrica%202021%20annual%20accounts%20-%20cyber%20deception%20pilot.md) [CounterCraft 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Red%20Electrica%20substation%20deception%20case%20-%20CounterCraft%202026.md)

## Facts

### Utility adoption, product scope and sustained operation

- **Electric Power Research Institute (2019).** One interviewed vendor had utility installations "only in the IT environment" (p.5). Original interview-based report as of October 2019. [Electric Power Research Institute 2019 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Deception%20Technology%20-%20Emerging%20Cyber%20Security%20Technology%20for%20Utilities.md)
- **Fortinet (undated).** The supported-protocol table includes "MODBUS, S7COMM, BACNET, IPMI, TRICONEX" and "DNP3" (IoT/OT row), also IEC104, Kamstrup and Guardian AST. Original product documentation accessed October 15, 2026. [Fortinet undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FortiDeceptor%20decoys%20-%20OT%20protocol%20support%20in%20version%205.2.2.md)
- **The Shadowserver Foundation (undated).** The feed covers "scanning activity against Industrial Control System (ICS) sensors (honeypots)" (Description). Original operational specification, accessed October 15, 2026. [The Shadowserver Foundation undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Honeypot%20ICS%20Scanner%20Events%20Report%20-%20Shadowserver.md)
- **S2 Grupo (2017).** The company says "In 2015 the company launched a Honeypot" which received "more than 5,500 attacks" over two years (opening bullets). Repeats its first research report, as of 2017; attack definition and underlying data are unavailable here. [S2 Grupo 2017 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/iHoney%20two-year%20deployment%20-%20S2%20Grupo%202017.md)
- **Swiss German University (2024).** The award was "USD 150,000" (report header). Original grant reporting for this project, not annual network operating expenditure. [Swiss German University 2024 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Intelligent%20Honeynet%20Threat%20Sharing%20Platform%20-%20APNIC%20grantee%20report.md)
- **PNDC (undated).** Named partners are UK Power Networks, SP Energy Networks, SSEN, Lupovis and PNDC; support comes from the "core research fund" (opening project paragraph). Original project description, accessed October 15, 2026; no amount supplied. [PNDC undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Lupovis%20power-network%20deception%20evaluation%20-%20PNDC.md)
- **Forescout Research - Vedere Labs (2025).** The sample comprised "these 11 devices" over 90 days (Overall Statistics), receiving over 60 million IDS-flagged requests. Original measurement; 97% were SNMP before filtering. Removing SNMP left roughly 3.5 million events; the two-thirds perimeter share then excludes comparator assets as well. [Forescout Research - Vedere Labs 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/OT%20Network%20Security%20Threats%20-%20Industrial%20Routers%20Under%20Attack.md)
- **Rickey (2021).** The technology was "licensed to Attivo Networks" (Shadow Figment: undermining ill intent). Original commercialization disclosure as of June 2, 2021. [Rickey 2021 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PNNL%20Shadow%20Figment%20-%20funding%20and%20Attivo%20licence.md)
- **Krasznay (2021).** Hungary's regulator established its energy E-ISAC in 2018; the authors' sensors were "up and running since 2018" (§§1–3, pp.175–177). Original account as of 2020; sensor numbers fell to 36 then exceeded 100 again (§2, p.176). This is **not US NERC E-ISAC**. [Krasznay 2021 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Possibilities%20and%20Limitations%20of%20Cyber%20Threat%20Intelligence%20in%20Energy%20Systems.md)

- Red Eléctrica's 2021 annual report records a CounterCraft pilot; it supplies no production-rollout, spending, captured-incident or sustained-operation evidence. [Red Eléctrica Corporación undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Red%20Electrica%202021%20annual%20accounts%20-%20cyber%20deception%20pilot.md)

- Sandia's November 2017 HADES release describes a three-year laboratory R&D grant; the inspected account identifies no utility installation, deployment date or continuing operation. [Sandia National Laboratories 2017 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Sandia%20HADES%20-%20deployment%20and%20LDRD%20funding%20claims.md)

- USAID's Tanzania assessment reports annual honeynet licence fees from a June 2022 government interview; it gives neither amount, vendor nor explicit payer. [Moshi 2023 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Tanzania%20Digital%20Ecosystem%20Country%20Assessment%20-%20honeypot%20funding.md)

- TZ-CERT reported 184,746 ICS-category attack events for 5–11 October 2026, down from 669,509 the previous week; these are sensor events, not confirmed controller compromises. [Tanzania Computer Emergency Response Team 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/TZ-CERT%20Honeypot%20Weekly%20Report%20-%205%20to%2011%20October%202026.md)

- CounterCraft's July 2026 Red Eléctrica retelling reports an alert less than two weeks after deployment and VPN reconnaissance; this is vendor evidence, with no deployment date or real-substation breach established. [CounterCraft 2026 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Red%20Electrica%20substation%20deception%20case%20-%20CounterCraft%202026.md)

### Funding, sensor footprint and reporting scope

- SISSDEN’s final consortium report claims over 250 sensors and 14 honeypot types, funded partly by €4.91 million EU support. Nearly two billion annual events span all honeypot services rather than ICS alone. [SISSDEN consortium undated f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/SISSDEN%20-%20operational%20sensor%20network%20and%20EU%20funding.md)

- NRECA Research describes a $4 million Project Guardian agreement spanning May 2024–April 2029; award scope does not establish expenditure or completed utility commissioning. [Project Guardian f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/NRECA%20Project%20Guardian%20-%20funding%20and%20member%20governance.md)

## Views

No separate views retained in this light organizing pass.

## Contradictions

Dated research deployments, lab trials, licensed technology, product documentation and sustained operational feeds establish different endpoints. The vendor’s attacks-per-plant extrapolation is not a representative utility attack rate.

## Key numbers

Counts, costs and clocks remain with their source-specific population and endpoint in Facts and Views.

## Open questions

No directly matching existing Q-note was found in the shared knowledge question filenames. Neighboring topic notes retain the related questions.

## Gaps

- Independent validation, production commissioning and continuing operation of named pilots; matched warning/response times and continuity after project grants.
- Whole-system operating cost, maintained staffing, current sensor coverage and demonstrated additionality over existing feeds.
- Blinded ground truth for AI, human and scripted visitors; traffic volume and commercial protocol coverage do not identify actor type.

## Sources

- [Possibilities and Limitations of Cyber Threat Intelligence in Energy Systems](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Possibilities%20and%20Limitations%20of%20Cyber%20Threat%20Intelligence%20in%20Energy%20Systems.md) · tier 1 · paper · 2021
- [CRITICAL: Honeypot ICS Scanner Events Report](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Honeypot%20ICS%20Scanner%20Events%20Report%20-%20Shadowserver.md) · tier 2 · webpage · undated
- [Deception Technology: Emerging Cyber Security Technology for Utilities](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Deception%20Technology%20-%20Emerging%20Cyber%20Security%20Technology%20for%20Utilities.md) · tier 2 · report · 2019
- [Digital Ecosystem Country Assessment (DECA): Tanzania](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Tanzania%20Digital%20Ecosystem%20Country%20Assessment%20-%20honeypot%20funding.md) · tier 2 · report · 2023
- [Intelligent Honeynet Threat Sharing Platform](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Intelligent%20Honeynet%20Threat%20Sharing%20Platform%20-%20APNIC%20grantee%20report.md) · tier 2 · report · 2024
- [Network Deception for Energy and Utilities: Detecting Substation and Grid Reconnaissance Early](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Red%20Electrica%20substation%20deception%20case%20-%20CounterCraft%202026.md) · tier 2 · post · 2026
- [OT Network Security Threats: Industrial Routers Under Attack](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/OT%20Network%20Security%20Threats%20-%20Industrial%20Routers%20Under%20Attack.md) · tier 2 · post · 2025
- [Periodic Reporting for period 2 - SISSDEN (Secure Information Sharing Sensor Delivery event Network)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/SISSDEN%20-%20operational%20sensor%20network%20and%20EU%20funding.md) · tier 2 · report · undated
- [TZ-CERT Honeypot Weekly Report: Period 5th to 11th October 2026](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/TZ-CERT%20Honeypot%20Weekly%20Report%20-%205%20to%2011%20October%202026.md) · tier 2 · report · 2026
- [An industrial infrastructure can receive more than 2,750 cyber-attacks per year](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/iHoney%20two-year%20deployment%20-%20S2%20Grupo%202017.md) · tier 3 · post · 2017
- [Evaluation of Lupovis cyber security deception solution in power networks](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Lupovis%20power-network%20deception%20evaluation%20-%20PNDC.md) · tier 3 · webpage · undated
- [FortiDeceptor decoys (FortiDeceptor 5.2.2 Administration Guide)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/FortiDeceptor%20decoys%20-%20OT%20protocol%20support%20in%20version%205.2.2.md) · tier 3 · webpage · undated
- [HADES creates alternate reality to mislead hackers](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Sandia%20HADES%20-%20deployment%20and%20LDRD%20funding%20claims.md) · tier 3 · article · 2017
- [PNNL’s Shadow Figment Technology Foils Cyberattacks](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/PNNL%20Shadow%20Figment%20-%20funding%20and%20Attivo%20licence.md) · tier 3 · article · 2021
- [Red Eléctrica Corporación, S.A. and Subsidiaries: Consolidated Annual Accounts and Consolidated Directors' Report, 2021](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Red%20Electrica%202021%20annual%20accounts%20-%20cyber%20deception%20pilot.md) · tier 3 · report · undated
- [Project Guardian 61-7A](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/NRECA%20Project%20Guardian%20-%20funding%20and%20member%20governance.md) · tier 3 · webpage

