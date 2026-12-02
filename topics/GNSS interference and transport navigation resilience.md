---
type: topic
title: "GNSS interference and transport navigation resilience"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# GNSS interference and transport navigation resilience

**Scope.** Aviation and maritime GNSS disruption, operational effects, measurement/attribution limits, conventional navigation, hidden dependencies, receiver recovery and complementary-navigation projects. Neighbors: [[Grid timing dependencies, spoofing and holdover]] and [[Shared infrastructure suppliers and fallback capacity]].

**Read this first.** This topic uses library source notes. Loss instances, flights, AIS anomalies, vessels and voluntary reports are different denominators, not casualty counts. AIS-only inference cannot locate emitters or identify actors; plans do not establish commissioned fallback coverage.

## Overview

- **IATA reports over one million signal-loss instances among about 24.6m processed flights, August 2021–June 2025.** Instances are not unique affected flights or verified spoofing; a spoofing-specific parameter was still being developed ([IATA f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/IATA%20GNSS%20interference%20safety%20risk%20assessment%20-%20July%202025.md)).
- **Operational effects coexist with conventional mitigations.** EASA describes false terrain warnings and uncoordinated climbs; Finnair's Tartu service suspension/resumption plan illustrates a particular approach dependency, without a fleet accident probability ([EASA f2–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EASA%20GNSS%20interference%20bulletin%202022-02R4%20-%20corrected%20July%202026.md); [Finnair f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Finnair%20Tartu%20flights%20and%20non-GPS%20approach%20-%20May%202024.md)).
- **Apparently alternative systems can retain GNSS dependencies.** RIN respondents report radar/display, communication and recovery problems, but this self-selected survey is not an investigated fleet-wide rate ([RIN f1–f4, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Impacts%20of%20GNSS%20interference%20on%20maritime%20safety%20-%20RIN%20January%202026.md)).
- **Attribution methods differ.** An AIS study cannot localize transmitters; ICAO's Russian-interference proceedings repeat states' spectrum sensing/triangulation evidence ([AIS study f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Large-scale%20maritime%20GPS%20spoofing%20measurement%20-%20Raymaker%20et%20al%202026.md); [ICAO f3–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ICAO%20Russian%20GNSS%20interference%20evidence%20and%20Article%2054k%20referral%20-%202025.md)).
- **Preserving conventional navigation and developing complements remain active programmes.** The European plan identifies uneven infrastructure/training; ORMOBASS was still ongoing when read in October 2026 ([Action plan f2–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/European%20aviation%20GNSS%20interference%20action%20plan%20-%20February%202026.md); [ORMOBASS f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ORMOBASS%20Baltic%20terrestrial%20R-Mode%20navigation%20project.md)).

## Facts

### Aviation exposure, effects and fallback

- EASA/IATA's June 2025 release quotes a 220% GPS loss-event increase between 2021 and 2024, without raw counts or exposure denominator; workshop recommendations include conventional navaids and contingency procedures ([EASA/IATA f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EASA%20and%20IATA%20GNSS%20interference%20plan%20and%20220%20percent%20claim%20-%20June%202025.md)).
- EASA's corrected July 2026 bulletin describes spurious-terrain-warning effects, including uncoordinated climbs, and explicitly makes its recommendations nonmandatory. It recommends retaining ILS/DME/VOR and preparing crews/controllers ([EASA f2–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EASA%20GNSS%20interference%20bulletin%202022-02R4%20-%20corrected%20July%202026.md)).
- The February 2026 European action plan targets containment for at least three years and identifies flight-inspection disruption, limited conventional infrastructure, inconsistent NOTAM criteria and unharmonized training ([Action plan f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/European%20aviation%20GNSS%20interference%20action%20plan%20-%20February%202026.md)).
- Traficom changed aviation reporting criteria in May 2024 and its maritime 2026 unit from reports to affected vessels, preventing an unqualified continuous trend comparison ([Traficom f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Finland%20GNSS%20interference%20statistics%20-%20Traficom%20October%202026.md)).
- Finnair attributes its April 29–May 31, 2024 Tartu suspension to interference preventing approaches/landings. Its May 16 statement forecasts resumption from June 2 after ground-radio approach changes ([Finnair f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Finnair%20Tartu%20flights%20and%20non-GPS%20approach%20-%20May%202024.md)).
- OPSGROUP's regional FIR analysis includes only 17,000 of 41,000 spoofed flights because last-position traceability is required. Its workgroup found no direct targeted civilian-aircraft attacks in its review and judged persistent corruption/warning workload serious ([OPSGROUP f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/GPS%20Spoofing%20Workgroup%20final%20report%20-%20OPSGROUP%202024.md)).
- IATA's July 2025 assessment uses over 300 participating operators and reports the loss-instance/processed-flight totals above; a spoofing-specific parameter was still being developed. Its recommendations include non-GNSS cross-checking and maintenance feedback ([IATA f1–f4, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/IATA%20GNSS%20interference%20safety%20risk%20assessment%20-%20July%202025.md)).

### Maritime measurement, symptoms and service

- Windward estimates 972 ships affected daily on average June 15–18, 2025, excluding short/brief anomalies without publishing numerical thresholds. Daily populations can overlap, and collision discussion does not establish causation ([Windward f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Gulf%20GPS%20interference%20vessel%20counts%20-%20Windward%20June%202025.md)).
- RIN's January 2026 report has 271 self-selected respondents, 212 reporting interference. It reports 51% mentioning radar effects, manual adjustment/power cycling “20% of the time” and 14% unsafe/unlawful situations; these remain the survey's descriptions rather than fleet-level investigated rates ([RIN f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Impacts%20of%20GNSS%20interference%20on%20maritime%20safety%20-%20RIN%20January%202026.md)).
- JMIC's June 18, 2025 update reports interference around Bandar Abbas/Hormuz/Arabian Gulf while monthly-average commercial traffic continues and no information points to closure/blockade ([JMIC f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/JMIC%20Hormuz%20interference%20and%20traffic%20update%20-%2018%20June%202025.md)).
- The maritime AIS study detects 17,936 anomaly episodes across 2,663 vessels and grades 31 zones as 13 corroborated, nine new and nine suggestive. It explicitly cannot localize transmitters or attribute actors ([AIS study f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Large-scale%20maritime%20GPS%20spoofing%20measurement%20-%20Raymaker%20et%20al%202026.md)).
- MARAD's historical 2022 advisory describes Mediterranean/Persian Gulf/Red Sea reports and recommends equipment-rich real-time reporting and independent collision-avoidance judgment. It expired March 8, 2023 ([MARAD 2022 f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/MARAD%20GPS%20interference%20and%20AIS%20spoofing%20advisory%20-%20September%202022.md)).
- MARAD's September 2026 advisory reports continuing significant Persian Gulf/Hormuz/Gulf of Oman interference and recommends radar ranges, visual bearings and secondary checks, without a vessel denominator or quantified backup guarantee ([MARAD 2026 f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/MARAD%20Gulf%20GNSS%20interference%20warning%20-%20September%202026.md)).
- NAVCEN GUIDE record 856 contains a June 15, 2025 mariner report off Bahrain affecting GPS/AIS/radar/ECDIS; NAVCEN found no known constellation/control anomaly or corroborating interagency report. The testimony alone does not verify hostile interference or each subsystem failure ([NAVCEN f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/USCG%20GPS%20user%20problem%20reports%20-%20Gulf%20and%20Red%20Sea%202025.md)).

### Attribution and institutional response

- ICAO's October 3, 2025 Assembly outcome endorses Council determinations and condemns recurring interference originating from DPRK and Russian territory through two resolutions; these are institutional determinations ([ICAO Assembly f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ICAO%20Assembly%20condemns%20Russian%20and%20DPRK%20GNSS%20interference%20-%20October%202025.md)).
- ICAO's Russian-interference paper repeats six states' affected-flight proportions from about 7.5% in May 2024 to 27.4% in April 2025 across six FIRs, alongside spectrum sensing/triangulation evidence and September 2 Council action ([ICAO Council f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ICAO%20Russian%20GNSS%20interference%20evidence%20and%20Article%2054k%20referral%20-%202025.md)).
- IMO/ICAO/ITU's March 2025 call urges conventional-navigation maintenance and coordinated reporting; it is a policy recommendation rather than funded/installed capacity ([UN agencies f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/IMO%20ICAO%20ITU%20call%20to%20protect%20satellite%20navigation%20-%20March%202025.md)).
- ORMOBASS lists November 2023–October 2026 implementation and ongoing status when read. Terrestrial R-Mode/onboard sensing are objectives, without independently verified commissioned coverage/accuracy in this reading ([ORMOBASS f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ORMOBASS%20Baltic%20terrestrial%20R-Mode%20navigation%20project.md)).

## Views

- IATA, EASA and the UN agencies recommend conventional aids, cross-checks, training and coordinated reporting. These are operational/policy recommendations without measured universal fallback effectiveness ([EASA/IATA v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EASA%20and%20IATA%20GNSS%20interference%20plan%20and%20220%20percent%20claim%20-%20June%202025.md); [EASA v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EASA%20GNSS%20interference%20bulletin%202022-02R4%20-%20corrected%20July%202026.md); [UN agencies v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/IMO%20ICAO%20ITU%20call%20to%20protect%20satellite%20navigation%20-%20March%202025.md)).
- RIN recommends independent cross-checks and removing avoidable GNSS dependencies; its reasoning uses respondents' reported problems, not an independently investigated casualty series ([RIN v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Impacts%20of%20GNSS%20interference%20on%20maritime%20safety%20-%20RIN%20January%202026.md)).

## Contradictions

- AIS-inferred zones and spectrum-localized signals have different attribution strength; their limitations are not mutually inconsistent ([AIS f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Large-scale%20maritime%20GPS%20spoofing%20measurement%20-%20Raymaker%20et%20al%202026.md); [ICAO f3–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ICAO%20Russian%20GNSS%20interference%20evidence%20and%20Article%2054k%20referral%20-%202025.md)).
- Changing reporting criteria and maritime units prevent treating the Finnish series as an unchanged annual measure ([Traficom f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Finland%20GNSS%20interference%20statistics%20-%20Traficom%20October%202026.md)).

## Key numbers

- IATA: over one million loss instances, about 24.6m flights, August 2021–June 2025 ([IATA f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/IATA%20GNSS%20interference%20safety%20risk%20assessment%20-%20July%202025.md)).
- Maritime AIS: 17,936 episodes, 2,663 vessels, 31 graded zones; these are distinct analytic units ([AIS f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Large-scale%20maritime%20GPS%20spoofing%20measurement%20-%20Raymaker%20et%20al%202026.md)).
- RIN: 271 respondents, 212 reporting interference, self-selected ([RIN f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Impacts%20of%20GNSS%20interference%20on%20maritime%20safety%20-%20RIN%20January%202026.md)).

## Open questions

The neighboring timing and shared-supplier topics retain wider resilience questions; no new shared Q-note is created.

## Gaps

Independent exposure-normalized series, investigated casualty causation, platform-specific hidden dependencies, receiver-recovery tests and measured real-world fallback coverage remain missing.

## Sources
- [European Aviation Action Plan for Ensuring Safe Operations during GNSS Interferences](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/European%20aviation%20GNSS%20interference%20action%20plan%20-%20February%202026.md) · tier 1 · report · 2026
- [Report of the 2024 GPS Spoofing Workgroup](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/GPS%20Spoofing%20Workgroup%20final%20report%20-%20OPSGROUP%202024.md) · tier 1 · report · 2024
- [Global Navigation Satellite System GNSS Radio Frequency Interference: Safety Risk Assessment, Version 5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/IATA%20GNSS%20interference%20safety%20risk%20assessment%20-%20July%202025.md) · tier 1 · report · 2025
- [Infraction of the Convention on International Civil Aviation by the Russian Federation - Global Navigation Satellite System (GNSS) Radio Frequency Interference (RFI)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ICAO%20Russian%20GNSS%20interference%20evidence%20and%20Article%2054k%20referral%20-%202025.md) · tier 1 · report · 2025
- [Impacts of GNSS Interference on Maritime Safety](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Impacts%20of%20GNSS%20interference%20on%20maritime%20safety%20-%20RIN%20January%202026.md) · tier 1 · report · 2026
- [She Spoofed Sea Ships by the Sea Shore: Measuring Large-Scale GPS Spoofing in Global Maritime Traffic](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Large-scale%20maritime%20GPS%20spoofing%20measurement%20-%20Raymaker%20et%20al%202026.md) · tier 1 · paper · 2026

- [EASA and IATA outline comprehensive plan to mitigate GNSS interference risks](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EASA%20and%20IATA%20GNSS%20interference%20plan%20and%20220%20percent%20claim%20-%20June%202025.md) · tier 3 · article · 2025
- [Global Navigation Satellite System Outage and Alterations Leading to Communication / Navigation / Surveillance Degradation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/EASA%20GNSS%20interference%20bulletin%202022-02R4%20-%20corrected%20July%202026.md) · tier 2 · report · 2026
- [Satellite navigation service interferences in Finland](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Finland%20GNSS%20interference%20statistics%20-%20Traficom%20October%202026.md) · tier 2 · dataset · 2024
- [Finnair resumes flights to Tartu](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Finnair%20Tartu%20flights%20and%20non-GPS%20approach%20-%20May%202024.md) · tier 3 · article · 2024
- [Middle East on the Precipice: GPS Jamming in the Arabian Gulf and Strait of Hormuz Disrupts 970 Ships Daily](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Gulf%20GPS%20interference%20vessel%20counts%20-%20Windward%20June%202025.md) · tier 2 · post · 2025
- [ICAO Assembly condemns GNSS Radio Frequency Interference originating from the DPRK and the Russian Federation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ICAO%20Assembly%20condemns%20Russian%20and%20DPRK%20GNSS%20interference%20-%20October%202025.md) · tier 3 · article · 2025
- [Protect satellite navigation from interference, UN agencies urge](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/IMO%20ICAO%20ITU%20call%20to%20protect%20satellite%20navigation%20-%20March%202025.md) · tier 2 · article · 2025
- [JMIC Advisory 008-25: Regional Tension - Impact on Maritime Security, Update 007](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/JMIC%20Hormuz%20interference%20and%20traffic%20update%20-%2018%20June%202025.md) · tier 3 · report · 2025
- [2022-010-Various-GPS Interference & AIS Spoofing](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/MARAD%20GPS%20interference%20and%20AIS%20spoofing%20advisory%20-%20September%202022.md) · tier 3 · report · 2022
- [2026-011-Persian Gulf, Strait of Hormuz and Gulf of Oman-Iranian Attacks on Commercial Vessels](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/MARAD%20Gulf%20GNSS%20interference%20warning%20-%20September%202026.md) · tier 3 · report · 2026
- [ORMOBASS: Operational R-Mode Baltic Sea System to support resilient navigation](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/ORMOBASS%20Baltic%20terrestrial%20R-Mode%20navigation%20project.md) · tier 3 · webpage
- [GPS User Issue Detection & Evaluation (GUIDE) Tool](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/USCG%20GPS%20user%20problem%20reports%20-%20Gulf%20and%20Red%20Sea%202025.md) · tier 2 · dataset
