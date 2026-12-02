---
type: topic
title: "Industrial safety-system compromise, bypasses and independence"
areas: ["Cyber and infrastructure resilience", "AI security and control"]
updated: 2026-10-19
written-by: "gpt-6 (Codex; serving variant not exposed)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Industrial safety-system compromise, bypasses and independence

**Scope.** TRITON/HatMan access and keyswitch authority, protective trips, bypass authorization, operability/action clocks, common-cause dependencies and the distinction between guidance and tested independence. [[Minimum equipment lists and time-limited degraded operation]] covers aviation dispatch relief. [[Software-independent grid protection]] covers grid design; [[Grid protection redundancy and common-cause dependencies]] covers shared protection failure.

**Read this first.** This note organizes library source records. Their reading, edition, attribution and verification limits apply; the organizer did not reopen primary publications or reproduce experiments.

## Overview

- **Mandiant reports that TRITON caused safety controllers to initiate a safe shutdown after redundant-unit code validation failed; the observed outcome was an automatic protective trip rather than an unprotected hazardous process.** [Attackers Deploy New ICS Attack Framework “TRITON” and Cause Operat… f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/TRITON%20first%20incident%20analysis%20-%20Mandiant%202017.md)

- **The HatMan malware analysis finds that an installed implant can change controller operation regardless of keyswitch position; authority after infection differs from the access conditions needed for initial programming.** [MAR-17-352-01 HatMan—Safety System Targeted Malware (Update B) f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/HatMan%20safety%20system%20targeted%20malware%20-%20CISA%202019.md)

- **Norway's RNNP report distinguishes the pooled number of barrier-test failures divided by tests from an equally weighted mean of installation-specific failure fractions; these are different estimands and do not measure cyber-defeated safeguards.** [RNNP 2025 Hovedrapport: Utviklingstrekk norsk sokkel — Risikonivå i… f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/RNNP%202025%20-%20offshore%20barrier%20test%20failure%20data.md)

- **Slowik's 2019 CRASHOVERRIDE artifact analysis reconstructs a module targeting four SIPROTEC relays but finds its byte-order implementation made the denial-of-service attempt inert; successful field protection disablement was not established.** [CRASHOVERRIDE: Reassessing the 2016 Ukraine Electric Power Event as… f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/CRASHOVERRIDE%20as%20protection-focused%20attack%20-%20Dragos%202019.md)

- **Bypass guidance separates approval, compensation, time bounds and shift visibility, while operational logs count commands rather than unavailable protection exposure.** The clause reproduction, inspection criteria, APOS recommendations and Johansen logs have different authority and units [Derbyshire f1–f2](../sources/AI%20security%20and%20control/2026-10-19/Derbyshire%202016%20-%20IEC%2061511%20edition%202%20bypass%20time%20requirements.md) [inspection criteria f1–f3](../sources/AI%20security%20and%20control/2026-10-19/JRC%20Safety%20Instrumented%20Functions%20-%20Deactivation%20inspection%20criteria.md) [APOS f1–f3](../sources/AI%20security%20and%20control/2026-10-19/SINTEF%20SIS%20follow-up%20guideline%202023%20-%20Bypass%20logs%20and%20shift%20handover.md) [Johansen f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Johansen%202011%20-%20Inhibits%20and%20overrides%20in%20operating%20plant%20logs.md).
- **Exposed stop functions can be used for denial of service.** A controlled industrial-radio study kept safety relays off and immediately defeated legitimate restart; it is experimental evidence, without current fleet prevalence [radio-controller study f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Industrial%20radio%20controllers%20-%20emergency%20stop%20abuse%202019.md).

## Facts

### TRITON access, hardware keys and observed effects

- Mandiant reports that TRITON caused safety controllers to initiate a safe shutdown after redundant-unit code validation failed; the observed outcome was an automatic protective trip rather than an unprotected hazardous process. [Attackers Deploy New ICS Attack Framework “TRITON” and Cause Operat… f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/TRITON%20first%20incident%20analysis%20-%20Mandiant%202017.md)

- The HatMan malware analysis finds that an installed implant can change controller operation regardless of keyswitch position; authority after infection differs from the access conditions needed for initial programming. [MAR-17-352-01 HatMan—Safety System Targeted Malware (Update B) f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/HatMan%20safety%20system%20targeted%20malware%20-%20CISA%202019.md)

- Mandiant's April 2019 TRITON profile reports an intrusion at a second critical-infrastructure facility; the disclosure does not establish a second successful safety-system sabotage. [TRITON Actor TTP Profile, Custom Attack Tools, Detections, and ATT&… f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/TRITON%20actor%20TTP%20profile%20-%20Mandiant%202019.md)

- The Gladkikh indictment alleges that malware was installed on June 2, 2017 while a safety controller's key was in PROGRAM mode and that a fault triggered emergency shutdown within minutes; this remains a prosecution allegation. [United States v. Evgeny Viktorovich Gladkikh — Indictment f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/United%20States%20v%20Gladkikh%20-%20TRITON%20indictment%20unsealed%202022.md)

- Schneider's December 2018 notification says the analyzed payload deployment requires the controller key in PROGRAM; that initial deployment condition does not establish protection against an implant already installed. [Security Notification – EcoStruxure Triconex Tricon V3 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Triconex%20Tricon%20security%20notification%20-%20Schneider%20Electric%202018.md)

- The Triconex advisory recommends migration to Tricon CX v11.4 plus malware-analysis and removal procedures, with some self-collection instructions behind a customer portal; advice and available procedures do not establish fleet remediation. [Schneider Electric Triconex Tricon (Update B) f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Triconex%20Tricon%20vulnerability%20advisory%20-%20CISA%202018.md)

- The March 2022 government TRITON warning says older controller versions remained in use, but provides no installed-base count or audited upgrade denominator. [TRITON Malware Remains Threat to Global Critical Infrastructure Ind… f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/TRITON%20remains%20threat%20to%20global%20critical%20infrastructure%20-%20FBI%202022.md)

- The 2018 TRISIS analysis finds RUN and REMOTE key positions can prevent initial infection yet cannot stop attacker control after the safety system is compromised. [TRISIS Takeaways: Defensive Techniques and Trench-Building for the … f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/TRISIS%20defensive%20techniques%20-%20Dragos%202018.md)

### SIS scope and lifecycle guidance

- IEC's catalog describes IEC 61511-1 as covering safety-system specification, design, installation, operation and maintenance; catalog inspection establishes scope rather than the adequacy or adoption of its unread clauses. [IEC 61511-1:2016+AMD1:2017 CSV — Functional safety – Safety instrum… f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/IEC%2061511-1%20-%20requirements%20and%20edition%20record.md)

- ISA's current catalog identifies ISA-TR84.00.09-2024 Part 1 as its safety-lifecycle cybersecurity report; the source note read the catalog rather than its substantive clauses, so no sufficiency claim follows. [ISA-TR84.00.09-2024 – Part 1, Cybersecurity Related to the Safety L… f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/ISA%20TR84.00.09%20-%20cybersecurity%20safety%20lifecycle%20editions.md)

### Protection independence and bypasses

- HSE's control-system incident compilation describes a radiation-door protection failure involving an authorized temporary software modification that was then forgotten; the case did not involve malicious access. [Out of control: Why control systems go wrong and how to prevent fai… f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Out%20of%20control%20-%20HSE%20control%20system%20failures%202003.md)

- HSE's 2023 vapour-recovery alert found overfill, over-temperature and emergency-stop functions dependent on the basic control system, with no independent remotely operated shutoff or overfill function. [Overfill of vapour recovery units f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Overfill%20of%20vapour%20recovery%20units%20-%20HSE%202023.md)

- The 2024 offshore functional-safety inspection guide requires credited protection layers to be independent of one another and the initiating cause, explicitly considering alarms generated by the same failed basic control system. [The Offshore Functional Safety Inspection Guide f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Offshore%20functional%20safety%20inspection%20guide%20-%20HSE%202024.md)

- CSB found an emergency air hose connected around the Formosa reactor's pressure interlock after the 2004 explosion; direct actuator supply could bypass an interlock that normally prevented opening above 10 psi. [Vinyl Chloride Monomer Explosion — Formosa Plastics Corporation, Il… f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Vinyl%20chloride%20monomer%20explosion%20at%20Formosa%20-%20CSB%202007.md)

- CSB found Bayer's relief design assumed active interlocks that had been bypassed, allowing accumulated reactive material to invalidate the relief assumptions; the described DCS interlocks were not all independent certified SIS. [Pesticide Chemical Runaway Reaction Pressure Vessel Explosion — Bay… f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Pesticide%20runaway%20explosion%20at%20Bayer%20Institute%20-%20CSB%202011.md)

- CSB found Petrolia's high-level shutdown did not interrupt an alternate emergency power supply, under which only a local switch could stop the pump; hardwired independence did not cover every actuation-energy path. [Uncontrolled Oleum Release: Petrolia, Pennsylvania (Three towns eva… f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Uncontrolled%20oleum%20release%20at%20INDSPEC%20-%20CSB%202009.md)

- ABB markets AC800M safety controllers as separate from the control system while providing dedicated engineering and DCS connectivity; product architecture is not adversarial validation. [ABB High Integrity f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Independent%20High%20Integrity%20Safety%20System%20-%20ABB.md)
- The 2013 assessment locates PPRO safety functions in hardware circuits/FPGA independently of Mark VIe/IONet, while separately documenting non-SIL communications. [PPRO assessment f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Mark%20VIe%20PPRO%20Functional%20Safety%20Assessment%20-%20exida%202013.md)
- GE's 2024 Mark VIeS brochure offers standalone safety functions but describes ControlST-developed applications executing on a real-time OS; standalone does not mean nonprogrammable. [GE Mark VIeS f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Mark%20VIeS%20Functional%20Safety%20System%20-%20GE%202024.md)
- Emerson's 2025 SIS description uses separate logic solvers/local safety networking and a keylock restricting downloads/upgrades; this is a vendor-described architecture. [Emerson SIS f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Ovation%20Safety%20Instrumented%20System%20with%20Electronic%20Marshalling%20-%20Emerson%202025.md)

- Derbyshire's 2016 paper reproduces IEC 61511 clauses requiring a defined maximum bypass time and compensating measures during repair/testing. This is secondary clause text pending checking against the consolidated standard; his eight-hour MTTR concern is practitioner judgment, not a universal cap [Derbyshire f1–f2/v1](../sources/AI%20security%20and%20control/2026-10-19/Derbyshire%202016%20-%20IEC%2061511%20edition%202%20bypass%20time%20requirements.md).
- The common SIF inspection criteria require line-management permission, implemented/documented alternatives before deactivation and a continuing overview of all unavailable functions, without a common duration limit [SIF criteria f1–f3](../sources/AI%20security%20and%20control/2026-10-19/JRC%20Safety%20Instrumented%20Functions%20-%20Deactivation%20inspection%20criteria.md).
- APOS's 2023 guideline recommends verification, status logging/visualization and shift handover for bypasses. It says diagnostic failures not acted on immediately should count as undetected in reliability calculations; this is methodological guidance, not a site measurement [APOS f1–f3](../sources/AI%20security%20and%20control/2026-10-19/SINTEF%20SIS%20follow-up%20guideline%202023%20-%20Bypass%20logs%20and%20shift%20handover.md).
- Johansen's historical logs count 4,025 interventions at facility D and 237 at E across 163 weeks, including activation/deactivation and repeated broadcasts. Long overlaps include a year-plus case; these are selected command logs without signal/exposure denominators or verified compensations [Johansen f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Johansen%202011%20-%20Inhibits%20and%20overrides%20in%20operating%20plant%20logs.md).
- NRC's Westinghouse model specifications generally start completion clocks at the responsible operator's determination; selected actions distinguish channel trip, temporary surveillance bypass and escalation. Bracketed alternatives and plant-specific adoption prevent treating the 72/12/4-hour examples as universal plant allowances [NUREG-1431 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/NRC%20NUREG-1431%20Rev%205%20-%20Reactor%20trip%20channel%20completion%20and%20bypass%20times.md).
- Comanche Peak inspectors reconstruct greater than 31 hours of inoperability after an August 2004 alarm and find the required six-hour protective configuration or subsequent 12-hour Mode 3 route unmet. The Green noncited violation is one compliance case, not a deliberate authorized bypass or an accident [NRC inspection f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Comanche%20Peak%202005%20inspection%20-%20Channel%20inoperable%20beyond%20required%20action%20time.md).

### Field reliability denominators

- Norway's RNNP report distinguishes the pooled number of barrier-test failures divided by tests from an equally weighted mean of installation-specific failure fractions; these are different estimands and do not measure cyber-defeated safeguards. [RNNP 2025 Hovedrapport: Utviklingstrekk norsk sokkel — Risikonivå i… f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/RNNP%202025%20-%20offshore%20barrier%20test%20failure%20data.md)

### Other attacks on protective functions

- Slowik's 2019 CRASHOVERRIDE artifact analysis reconstructs a module targeting four SIPROTEC relays but finds its byte-order implementation made the denial-of-service attempt inert; successful field protection disablement was not established. [CRASHOVERRIDE: Reassessing the 2016 Ukraine Electric Power Event as… f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/CRASHOVERRIDE%20as%20protection-focused%20attack%20-%20Dragos%202019.md)

- Langner's Stuxnet reverse engineering claims an older payload supplanted legitimate Cascade Protection System actuator outputs; it does not establish a verified count of defeated plant safeguards or a known operational outcome. [To Kill a Centrifuge: A Technical Analysis of What Stuxnet’s Creato… f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/To%20Kill%20a%20Centrifuge%20-%20Langner%202013.md)

- The January 2019 industrial-radio study tests devices from seven vendors and demonstrates injected stops keeping safety relays off and immediately disabling legitimate restart. This controlled/on-site research supplies no malicious field-incident denominator or 2026 fleet remediation status [radio-controller study f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Industrial%20radio%20controllers%20-%20emergency%20stop%20abuse%202019.md).
- A 2023 digital-twin experiment gives the attacker network insertion and demonstrates forged GOOSE false trips disconnecting modeled loads. Its described relay action is simulated, despite physical IEDs elsewhere in the platform, and is not an energized utility-breaker or independent-protection test [digital-twin study f1–f2 and methods](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/GOOSE%20false%20protective%20trip%20-%20BCIT%20digital%20twin%20experiment%202023.md).

## Views

### Protection independence and bypasses

- Shell's practitioner account recommends nonprogrammable mitigation when both a high-consequence initiating event and every credited barrier can be hacked; it supplies no public site count or measured accident reduction. [Cyber-related process hazard analysis v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cyber-related%20process%20hazard%20analysis%20-%20ISA%202020.md)

### Field reliability denominators

- The petroleum safety-system common-cause study reports beta factors above many existing data sources; numerical beta values were not verified in the material read. [Common cause failures in safety-instrumented systems: Using field e… v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Common%20cause%20failures%20in%20SIS%20field%20experience%20-%20Hauge%202016.md)

## Contradictions

The records use different populations, legal statuses and endpoints. No additional direct contradiction is identified in this organizing pass.

## Key numbers

Source-specific quantities and their limits are given in Facts and Views; no pooled rate is inferred.

## Open questions

No directly matching existing Q-note was identified in the current shared question set; the unresolved evidence needs remain in Gaps.

## Gaps

A representative count of cyber-defeated barriers, independent adversarial validation of deployed protection and a denominator separating tests, installations and initiating events are absent. Catalogue scope is not evidence that every lifecycle clause was read or adopted.

## Sources

- [MAR-17-352-01 HatMan—Safety System Targeted Malware (Update B)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/HatMan%20safety%20system%20targeted%20malware%20-%20CISA%202019.md) · tier 1 · report · 2019
- [Overfill of vapour recovery units](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Overfill%20of%20vapour%20recovery%20units%20-%20HSE%202023.md) · tier 1 · report · 2023
- [Pesticide Chemical Runaway Reaction Pressure Vessel Explosion — Bayer CropScience, Institute, West Virginia](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Pesticide%20runaway%20explosion%20at%20Bayer%20Institute%20-%20CSB%202011.md) · tier 1 · report · 2011
- [RNNP 2025 Hovedrapport: Utviklingstrekk norsk sokkel — Risikonivå i norsk petroleumsvirksomhet](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/RNNP%202025%20-%20offshore%20barrier%20test%20failure%20data.md) · tier 1 · report · 2026
- [Schneider Electric Triconex Tricon (Update B)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Triconex%20Tricon%20vulnerability%20advisory%20-%20CISA%202018.md) · tier 1 · report · 2018
- [TRITON Malware Remains Threat to Global Critical Infrastructure Industrial Control Systems (ICS)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/TRITON%20remains%20threat%20to%20global%20critical%20infrastructure%20-%20FBI%202022.md) · tier 1 · report · 2022
- [Uncontrolled Oleum Release: Petrolia, Pennsylvania (Three towns evacuated)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Uncontrolled%20oleum%20release%20at%20INDSPEC%20-%20CSB%202009.md) · tier 1 · report · 2009
- [United States v. Evgeny Viktorovich Gladkikh — Indictment](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/United%20States%20v%20Gladkikh%20-%20TRITON%20indictment%20unsealed%202022.md) · tier 1 · report · 2021
- [Vinyl Chloride Monomer Explosion — Formosa Plastics Corporation, Illiopolis, Illinois](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Vinyl%20chloride%20monomer%20explosion%20at%20Formosa%20-%20CSB%202007.md) · tier 1 · report · 2007
- [IEC 61508 Functional Safety Assessment: Mark VIe PPRO Protection Module](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Mark%20VIe%20PPRO%20Functional%20Safety%20Assessment%20-%20exida%202013.md) · tier 1 · report · 2013
- [Standard Technical Specifications — Westinghouse Plants: Specifications (NUREG-1431, Revision 5, Volume 1)](../sources/AI%20security%20and%20control/2026-10-19/NRC%20NUREG-1431%20Rev%205%20-%20Reactor%20trip%20channel%20completion%20and%20bypass%20times.md) · tier 1 · report · 2021
- [Attackers Deploy New ICS Attack Framework “TRITON” and Cause Operational Disruption to Critical Infrastructure](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/TRITON%20first%20incident%20analysis%20-%20Mandiant%202017.md) · tier 2 · post · 2017
- [Common cause failures in safety-instrumented systems: Using field experience from the petroleum industry](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Common%20cause%20failures%20in%20SIS%20field%20experience%20-%20Hauge%202016.md) · tier 2 · paper · 2016
- [CRASHOVERRIDE: Reassessing the 2016 Ukraine Electric Power Event as a Protection-Focused Attack](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/CRASHOVERRIDE%20as%20protection-focused%20attack%20-%20Dragos%202019.md) · tier 2 · report · 2019
- [Cyber-related process hazard analysis](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Cyber-related%20process%20hazard%20analysis%20-%20ISA%202020.md) · tier 2 · article · 2020
- [Out of control: Why control systems go wrong and how to prevent failure](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Out%20of%20control%20-%20HSE%20control%20system%20failures%202003.md) · tier 2 · report · 2003
- [Security Notification – EcoStruxure Triconex Tricon V3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Triconex%20Tricon%20security%20notification%20-%20Schneider%20Electric%202018.md) · tier 2 · report · 2018
- [The Offshore Functional Safety Inspection Guide](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Offshore%20functional%20safety%20inspection%20guide%20-%20HSE%202024.md) · tier 2 · report · 2024
- [To Kill a Centrifuge: A Technical Analysis of What Stuxnet’s Creators Tried to Achieve](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/To%20Kill%20a%20Centrifuge%20-%20Langner%202013.md) · tier 2 · report · 2013
- [TRISIS Takeaways: Defensive Techniques and Trench-Building for the Blue Team](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/TRISIS%20defensive%20techniques%20-%20Dragos%202018.md) · tier 2 · post · 2018
- [TRITON Actor TTP Profile, Custom Attack Tools, Detections, and ATT&CK Mapping](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/TRITON%20actor%20TTP%20profile%20-%20Mandiant%202019.md) · tier 2 · post · 2019
- [IEC 61511-1:2016+AMD1:2017 CSV — Functional safety – Safety instrumented systems for the process industry sector – Part 1: Framework, definitions, system, hardware and application programming requirements](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/IEC%2061511-1%20-%20requirements%20and%20edition%20record.md) · tier 3 · standard · 2017
- [ISA-TR84.00.09-2024 – Part 1, Cybersecurity Related to the Safety Lifecycle](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/ISA%20TR84.00.09%20-%20cybersecurity%20safety%20lifecycle%20editions.md) · tier 3 · standard · 2024
- [Independent High Integrity](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Independent%20High%20Integrity%20Safety%20System%20-%20ABB.md) · tier 3 · webpage
- [Mark VIeS – A SIL 2 and SIL 3 functional safety system for today’s connected world](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Mark%20VIeS%20Functional%20Safety%20System%20-%20GE%202024.md) · tier 2 · report · 2024
- [Ovation™ Safety Instrumented System (SIS) with Electronic Marshalling](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Ovation%20Safety%20Instrumented%20System%20with%20Electronic%20Marshalling%20-%20Emerson%202025.md) · tier 2 · report · 2025
- [Comanche Peak Steam Electric Station Units 1 and 2 — NRC Problem Identification and Resolution Inspection Report 05000445/2005009 and 05000446/2005009](../sources/AI%20security%20and%20control/2026-10-19/Comanche%20Peak%202005%20inspection%20-%20Channel%20inoperable%20beyond%20required%20action%20time.md) · tier 2 · report · 2005
- [The long awaited IEC 61511 edition 2 and what it means for the process industry](../sources/AI%20security%20and%20control/2026-10-19/Derbyshire%202016%20-%20IEC%2061511%20edition%202%20bypass%20time%20requirements.md) · tier 2 · paper · 2016
- [Inhibits and Overrides: Applications Seen in a Safety Perspective](../sources/AI%20security%20and%20control/2026-10-19/Johansen%202011%20-%20Inhibits%20and%20overrides%20in%20operating%20plant%20logs.md) · tier 2 · report · 2011
- [Common Inspection Criteria — Safety Instrumented Functions](../sources/AI%20security%20and%20control/2026-10-19/JRC%20Safety%20Instrumented%20Functions%20-%20Deactivation%20inspection%20criteria.md) · tier 3 · webpage
- [Guideline for follow-up of Safety Instrumented Systems (SIS) in the operating phase — An APOS project report](../sources/AI%20security%20and%20control/2026-10-19/SINTEF%20SIS%20follow-up%20guideline%202023%20-%20Bypass%20logs%20and%20shift%20handover.md) · tier 2 · report · 2023
- [Analysis of a Digital Twin Model Power System Cyber-Attack to Develop a NIST Cybersecurity Framework Control Profile](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/GOOSE%20false%20protective%20trip%20-%20BCIT%20digital%20twin%20experiment%202023.md) · tier 2 · paper · 2023
- [A Security Analysis of Radio Remote Controllers for Industrial Applications](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Industrial%20radio%20controllers%20-%20emergency%20stop%20abuse%202019.md) · tier 2 · report · 2019
