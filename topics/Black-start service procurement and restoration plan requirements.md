---
type: topic
title: "Black-start service procurement and restoration plan requirements"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-11-05
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Black-start service procurement and restoration plan requirements

**Scope.** Restoration-plan implementation dates, black-start procurement, contractual startup/endurance requirements and assurance submissions. [[Critical grid asset selection and restoration targets]] covers asset criticality and service outcomes; [[Grid restoration exercises and readiness evidence]] covers what was actually tested.

**Read this first.** This topic organizes existing library source notes, preserving their reading, edition and attribution limits. It does not newly verify the underlying records.

## Overview

- **Restoration obligations have different clocks.** The EU code separates plan design from transmission-measure implementation; SONI's action-plan and startup targets begin at assessment and alert milestones. [EU code f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EU%20electricity%20emergency%20and%20restoration%20code%20-%20Regulation%202017-2196.md) [SONI design f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Northern%20Ireland%20System%20Restoration%20Plan%20-%20SONI%202020.md)
- **A service roster does not guarantee load restoration.** Transpower's procurement plan uses reasonable endeavours to contract two sites per island. [Transpower f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/New%20Zealand%20ancillary%20services%20procurement%20plan%202025%20-%20Black%20start.md)
- **Contractual resilience starts at a specified event.** ESO's battery-anchor FAQ specifies 72 hours from service commencement rather than blackout onset. [ESO FAQ f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GB%20restoration%20competitive%20tenders%20-%20Battery%20eligibility%20and%20resilience%20FAQ%202023.md)

- **CAISO, Eskom, IESO and PJM define different test, retest and qualification rules.** Affirmation, qualified repair targets and scheduled retests are not observed successful tests. [CAISO f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/CAISO%20Black-Start%20Testing%20-%20Retest%20Gate%20and%20Capability%20Affirmation.md); [Eskom f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Eskom%20Black-Start%20Standard%20-%20Retest%20Duties%20and%20Certification%20Limits.md); [IESO f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Ontario%20Restoration%20Plan%20-%20Support-System%20Tests%20and%20Retest%20Evidence.md); [PJM f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/PJM%20Black-Start%20Tariff%20-%20Retesting%20and%20Revenue%20Restoration%20Gates.md)

## Facts

### Restoration plans, tests and targets

- CAISO permits capability affirmation when operating conditions prevent test energization of the high-side bus, with a physical alternative requiring five minutes stable. Failure to correct defects and pass a retest within ninety days loses Black Start status; this is a test rule rather than a facility compliance record. [CAISO f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/CAISO%20Black-Start%20Testing%20-%20Retest%20Gate%20and%20Capability%20Affirmation.md)

- Eskom requires successful black-start tests every three years with alternating full/partial scope. Defect resolution is to be pursued within two weeks or as soon as practically possible, with written progress feedback; the qualified target is not an unconditional two-week repair deadline. [Eskom f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Eskom%20Black-Start%20Standard%20-%20Retest%20Duties%20and%20Certification%20Limits.md)

- IESO requires blackout startup and station-service resupply tests every twelve calendar months, including auxiliary/control-aid checks. Failed tests require immediate/written reporting, remedial actions, estimated implementation and a retest date; this does not document a successful retest. [IESO f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Ontario%20Restoration%20Plan%20-%20Support-System%20Tests%20and%20Retest%20Evidence.md)

- PJM allows ten days for a successful retest without financial penalty. Otherwise monthly revenue is forfeited from first failure until successful annual testing; failure to repair/pass within ninety days ends qualification, and an extension does not restore revenue before a pass. These are tariff rules, not observed decisions. [PJM f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/PJM%20Black-Start%20Tariff%20-%20Retesting%20and%20Revenue%20Restoration%20Gates.md)

- The EU emergency/restoration code separately required plan design by December 2018 and implementation of transmission-system measures by December 2019. These are implementation dates. [European Commission f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EU%20electricity%20emergency%20and%20restoration%20code%20-%20Regulation%202017-2196.md)
- CRU's February 2022 decision approves EirGrid's test plan after a missed original submission deadline; it does not demonstrate twelve-hour national restoration. [CRU 2022 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/CRU%20approval%20of%20Ireland%20restoration%20Test%20Plan%202022.md)
- EirGrid's 2020 public restoration-design document is explicitly not the operational blackout plan; its sequence targets transmission-network recovery. [EirGrid 2020 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Ireland%20System%20Restoration%20Plan%20-%20EirGrid%202020.md)
- Transpower's 2025 procurement plan requires reasonable endeavours to contract two black-start sites per island; response times are contract-specific. [Transpower 2025 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/New%20Zealand%20ancillary%20services%20procurement%20plan%202025%20-%20Black%20start.md)
- New Zealand's October 2026 code requires normal operation as soon as possible, qualified by generation, grid capability and available information, without a universal hour/load threshold. [Electricity Authority f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/New%20Zealand%20Code%20Part%208%20-%20Restoration%20duty%20October%202026.md)
- AEMO's FY2024–25 report counts 11 contracted restart services and identifies a north-of-Bundaberg after-hours capability of up to 705 MW within four hours against an 825 MW requirement. [AEMO 2025 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Non%20Market%20Ancillary%20Services%20NMAS%20report%202024-25.md)
- Nordic RCC reports performing its documentation-consistency task in 2024, but says TSOs do not provide their actual defence/restoration plans. [Nordic RCC 2024 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Nordic%20RCC%20Annual%20Report%202024%20-%20Restoration%20plan%20consistency.md)
- SONI's public design sets 30 minutes for action-plan formulation after assessing the blackout and one hour for stable black-start operation after Blue Alert issuance; these clocks begin at different events. [SONI 2020 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Northern%20Ireland%20System%20Restoration%20Plan%20-%20SONI%202020.md)
- ESO's restoration FAQ says batteries already operate in the market, without named capacity, and assigns 72-hour anchor resilience from service commencement. [ESO FAQ f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GB%20restoration%20competitive%20tenders%20-%20Battery%20eligibility%20and%20resilience%20FAQ%202023.md)

- The Scottish Government's January 2023 draft strategy names Drax and Cruachan as existing restoration-service providers that participated in a successful March 2022 test reconnecting northern England and Scotland. This is a secondary account of a test and provider status, without an award round or contracted capacity. [Scottish Government 2023 f1, f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Scottish%20draft%20energy%20strategy%202023%20-%20Drax%20and%20Cruachan%20restoration%20test.md)

- Australia's Reliability Panel's December 2025 determination replaces the restart standard from July 1, 2027, setting prospective procurement targets of island formation within two hours and supply capability for 50% of forecast annual-average underlying demand within eight hours. These targets and 95% island-formation reliability are not observed all-customer restoration guarantees. [Reliability Panel 2025 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/System%20restart%20review%20-%20Reliability%20Panel%20final%20determination%202025.md)

### Procurement prices, qualification and contract boundaries

- FERC's September 2011 Ravenswood order repeats the generator's report that its March 11 black-start test took 8 h 27 min against an eight-hour tariff limit, attributing the delay to a faulty relay later replaced. FERC denied the waiver regardless of cause: completed startup did not meet the tariff's operational-readiness deadline. The record is an adjudication of submitted evidence, rather than a FERC-observed blackout restoration. [FERC 2011 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/TC%20Ravenswood%20-%20Completed%20Black-Start%20Test%20Failed%20Its%20Deadline.md)

- ERCOT's 2027–29 solicitation addresses QSE-controlled Generation Resources without explicit battery admission in the inspected text and sets a qualified 72-hour backup-fuel requirement. [ERCOT RFP f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ERCOT%202027-2029%20Black%20Start%20RFP%20-%20Hydro%20exemption%20and%20eligibility%20limits.md)
- ESO's May 2021 Northern tender result selects eight providers for £53.8 million over three years; award value and provider count do not measure delivered restoration. [ESO Northern tender f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GB%20northern%20restoration%20tender%20results%202022-25.md)
- ESO's November 2020 result selects six providers for £84.2 million over July 2022–June 2027; the contractual term is distinct from observed commencement. [ESO South West tender f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GB%20South%20West%20and%20Midlands%20black-start%20tender%20results%202022-27.md)

- PJM's April 2026 Manual 12 includes energy storage among eligible fuel-assured resources, normally requires dead-bus connection within three hours of request, and specifies three starts/sixteen hours at full load subject to stated exceptions. The request clock differs from blackout onset. [PJM Manual 12 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/PJM%20Manual%2012%20Balancing%20Operations%20-%20Storage%20black-start%20rules%202026.md)
- PJM Manual 36 says its communications procedures assume normal telecom availability while requiring familiarity with alternatives. The baseline assumption remains relevant when assessing hostile-outage plans. [PJM Manual 36 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/PJM%20Manual%2036%20-%20System%20Restoration%20June%202026.md)
- Australia's January 2021 System Restart Standard explicitly sets procurement capability targets rather than an operational guarantee in a major disruption; its times do not refer to all-customer restoration. [Restart Standard f1–f2, f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/System%20Restart%20Standard%20-%20Australian%20Reliability%20Panel%202021.md)

- TRIG's February 2025 annual report names offshore wind farm Hornsea One as an ESR top-up tender winner with a five-year contract scheduled from November 2025. The investor's award disclosure predates commencement and provides no restoration commissioning or delivered-performance result. [TRIG 2025 f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/TRIG%20Annual%20Report%202024%20-%20Hornsea%20One%20restoration%20top-up%20contract.md)

## Views

## Contradictions

The evidence retains its separate populations, endpoints and source status; no pooled estimate is supplied.

## Key numbers

Numbers remain attached to their source, date and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

- Contracts, provider counts, approval and documentation checks do not establish delivered restoration during a blackout with hostile controls.

## Sources
- [Commission Regulation (EU) 2017/2196 of 24 November 2017 establishing a network code on electricity emergency and restoration](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/EU%20electricity%20emergency%20and%20restoration%20code%20-%20Regulation%202017-2196.md) · tier 1 · legislation · 2017
- [Design of the System Restoration Plan for Ireland](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Ireland%20System%20Restoration%20Plan%20-%20EirGrid%202020.md) · tier 1 · report · 2020
- [Ancillary services procurement plan](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/New%20Zealand%20ancillary%20services%20procurement%20plan%202025%20-%20Black%20start.md) · tier 1 · standard · 2025
- [Electricity Industry Participation Code 2010, Part 8: Common quality](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/New%20Zealand%20Code%20Part%208%20-%20Restoration%20duty%20October%202026.md) · tier 1 · legislation · 2026
- [Design of the System Restoration Plan for Northern Ireland](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Northern%20Ireland%20System%20Restoration%20Plan%20-%20SONI%202020.md) · tier 1 · report · 2020
- [PJM Manual 12: Balancing Operations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/PJM%20Manual%2012%20Balancing%20Operations%20-%20Storage%20black-start%20rules%202026.md) · tier 1 · standard · 2026
- [The System Restart Standard](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/System%20Restart%20Standard%20-%20Australian%20Reliability%20Panel%202021.md) · tier 1 · standard · 2021
- [Review of the system restart standard: final determination](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/System%20restart%20review%20-%20Reliability%20Panel%20final%20determination%202025.md) · tier 1 · report · 2025
- [TC Ravenswood, LLC: Order on Waiver Requests and Request for Settlement Conference](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/TC%20Ravenswood%20-%20Completed%20Black-Start%20Test%20Failed%20Its%20Deadline.md) · tier 1 · report · 2011
- [Certification and Performance Monitoring Standard for System Restoration Services](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Eskom%20Black-Start%20Standard%20-%20Retest%20Duties%20and%20Certification%20Limits.md) · tier 1 · standard · 2024
- [Part 7.8: Ontario Power System Restoration Plan](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Ontario%20Restoration%20Plan%20-%20Support-System%20Tests%20and%20Retest%20Evidence.md) · tier 1 · report · 2024
- [Schedule 6A: Black Start Service](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/PJM%20Black-Start%20Tariff%20-%20Retesting%20and%20Revenue%20Restoration%20Gates.md) · tier 1 · standard

- [Decision to approve ‘Test Plan’ submitted by EirGrid under EU Regulation 2017/2196 Emergency & Restoration](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/CRU%20approval%20of%20Ireland%20restoration%20Test%20Plan%202022.md) · tier 2 · report · 2022
- [Black Start Services Request for Proposal: January 1, 2027–December 31, 2029](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/ERCOT%202027-2029%20Black%20Start%20RFP%20-%20Hydro%20exemption%20and%20eligibility%20limits.md) · tier 2 · report · 2025
- [Results of the Electricity System Restoration Tender for the Northern Region 2022-25](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GB%20northern%20restoration%20tender%20results%202022-25.md) · tier 2 · report · 2021
- [Electricity System Restoration (ESR) Competitive Procurement Events/Tenders: FAQs](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GB%20restoration%20competitive%20tenders%20-%20Battery%20eligibility%20and%20resilience%20FAQ%202023.md) · tier 2 · report · 2023
- [Results of the Black Start Tender for the South West & Midlands 2022-27](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/GB%20South%20West%20and%20Midlands%20black-start%20tender%20results%202022-27.md) · tier 2 · report · 2020
- [Non Market Ancillary Services (NMAS) report 2024-25](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Non%20Market%20Ancillary%20Services%20NMAS%20report%202024-25.md) · tier 2 · report · 2025
- [Nordic RCC A/S Annual Report 2024](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Nordic%20RCC%20Annual%20Report%202024%20-%20Restoration%20plan%20consistency.md) · tier 2 · report · 2025
- [PJM Manual 36: System Restoration](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/PJM%20Manual%2036%20-%20System%20Restoration%20June%202026.md) · tier 2 · report · 2026
- [Draft Energy Strategy and Just Transition Plan](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Scottish%20draft%20energy%20strategy%202023%20-%20Drax%20and%20Cruachan%20restoration%20test.md) · tier 3 · report · 2023
- [TRIG Annual Report 2024](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/TRIG%20Annual%20Report%202024%20-%20Hornsea%20One%20restoration%20top-up%20contract.md) · tier 2 · report · 2025
- [Black Start Resource Testing](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/CAISO%20Black-Start%20Testing%20-%20Retest%20Gate%20and%20Capability%20Affirmation.md) · tier 2 · standard · 2026