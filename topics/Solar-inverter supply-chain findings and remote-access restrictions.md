---
type: topic
title: "Solar-inverter supply-chain findings and remote-access restrictions"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Solar-inverter supply-chain findings and remote-access restrictions

**Scope.** Solar-inverter supply-chain allegations, official accounts and product-identification limits; national remote-access restrictions, EU funding/product-rule measures, and industry recommendations. The unidentified Danish component episode is retained as a boundary case, without treating it as a confirmed inverter finding. Broader generation/storage access rules retain their actual asset scope. [[Distributed energy resource compromise and grid stability]] covers demonstrated device control, electrical consequences, protection and trusted recovery; [[Bulk-power equipment security and supply-chain mandates]] covers broader equipment procurement, and [[Industrial remote access and isolation boundaries]] covers session and connectivity controls.

**Read this first.** This topic organizes the library source notes and preserves their edition, reading and attribution limits. Original publications were not newly rechecked in this organizing pass.

## Overview

- **The checked official statements leave product identity and covert function unresolved.** Hermans says investigators, methods, products and suppliers behind the US report were unknown; Aagaard and Christensen describe a Danish pre-connection finding without establishing inverter identity, origin, radio function or malicious intent. [Hermans 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Netherlands%20-%20Ministerial%20reply%20on%20alleged%20hidden%20inverter%20devices%20July%202025.md) [Aagaard 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Denmark%20-%20Minister%20on%20unexpected%20energy%20equipment%20components%20May%202025.md) [Christensen 2025 f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Green%20Power%20Denmark%20-%20Unexpected%20imported%20components%20statement%20May%202025.md)
- **A later institutional mention is not an independent discovery.** Estonia's RIA explicitly attributes the inverter story to The Times, while Powerlink cites Reuters/PV Magazine; neither passage supplies its own installed-device inspection. [RIA May 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Estonia%20RIA%20-%20May%202025%20bulletin%20repeats%20hidden%20inverter%20reporting.md) [Powerlink 2026 f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Powerlink%20-%20Inverter%20allegations%20in%20cyber%20investment%20case%20January%202026.md)
- **Lithuania's enacted restriction targets access authority and specified cohorts.** The law covers generation/storage above 100 kW, generally commenced May 1, 2025 and gave specified existing cohorts until May 1, 2026 to comply, with a separate May 31 declaration deadline. It does not itself mandate replacing every Chinese-made inverter. [Lithuania 2024 f1–f5, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Lithuania%20Law%20XIV-3092%20-%20Remote%20control%20of%20generation%20and%20storage.md)
- **The Czech warning requires scoped risk treatment rather than an unconditional ban.** NÚKIB classifies specified China-linked data transfers and remote administration as a high threat for regulated entities. Its separate 95–99% origin estimate concerns small asymmetric Czech inverters, not the entire solar market or verified hidden modules. [NÚKIB 2025 warning f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/NUKIB%20-%20Warning%20on%20China%20data%20transfer%20and%20remote%20administration%20September%202025.md) [NÚKIB 2025 analysis f1, f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/NUKIB%20-%20Chinese%20inverters%20in%20small%20PV%20plants%20threat%20analysis%202025.md)
- **EU policy statements have different dates and status.** The 2025 replies describe assessment/toolbox work and unresolved certification; the June 2026 roadmap says EU funding has been restricted for high-risk-supplier inverters while describing a broader Cybersecurity Act mechanism as proposed. The underlying interim funding guidance was not obtained. [Virkkunen 2025 f1, f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/European%20Commission%20-%20Hidden%20inverter%20modules%20reply%20E-002219-2025.md) [Jørgensen 2025 f1, f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/European%20Commission%20-%20PV%20inverter%20toolbox%20reply%20P-001967-2025.md) [Commission 2026 f1, f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/European%20Commission%20-%20Energy%20digitalisation%20roadmap%20inverter%20funding%20restriction%202026.md)
- **The DNV/SolarPower Europe model work predates the May 2025 allegation.** Its April report recommends limits on aggregated remote control, delayed updates and end-to-end controls. Commissioned grid analysis and ENTSO-E model permission do not establish that concealed devices were found or that the recommendations were adopted. [Davidson et al. 2025 f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Solutions%20for%20PV%20Cyber%20Risks%20to%20Grid%20Stability%20-%20DNV%20SolarPower%20Europe%202025.md) The battery comparators likewise separate enacted DoD procurement authority from a House-passed DHS proposal, both with prospective October 2027 starts. [US Congress NDAA f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/FY2024%20NDAA%20-%20Section%20154%20battery%20procurement%20restriction.md), [US Congress H.R.1166 f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Decoupling%20from%20Foreign%20Adversarial%20Battery%20Dependence%20Act%20-%202025%20bills.md).

## Facts

### EU funding, product rules and assessment status

- Virkkunen's July 29, 2025 parliamentary answer describes a planned solar-infrastructure risk assessment and unresolved certification decisions. Awareness of reported hidden modules is not independent confirmation of them, and the answer supplies no adopted inverter-certification change. [Virkkunen and Commission 2025 f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/European%20Commission%20-%20Hidden%20inverter%20modules%20reply%20E-002219-2025.md)

- Jørgensen's August 12, 2025 answer says an ICT supply-chain toolbox was in preparation and PV inverters fall under CRA essential requirements. It establishes neither an adopted inverter ban nor that all CRA obligations were already applicable. [Jørgensen and Commission 2025 f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/European%20Commission%20-%20PV%20inverter%20toolbox%20reply%20P-001967-2025.md)

- The Commission's June 2026 energy-AI roadmap reports restrictions on EU funding for projects involving high-risk-supplier inverters, while describing a broader Cybersecurity Act mechanism as a new proposal. The source-note reader did not obtain the underlying interim funding guidance, exceptions or transition terms. [European Commission 2026 f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/European%20Commission%20-%20Energy%20digitalisation%20roadmap%20inverter%20funding%20restriction%202026.md)

### Repeated reporting and investigation requests

- Scott and Blackburn's June 4, 2025 letter asks Commerce to investigate inverters and other power-system equipment under ICTS authorities, citing recent reporting. A request establishes neither an investigation's commencement/results nor covert-hardware confirmation. [Scott and Blackburn 2025 f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Scott%20Blackburn%20-%20Request%20to%20investigate%20Chinese%20grid%20components%20June%202025.md)

- Estonia’s RIA bulletin explicitly attributes hidden-inverter communications claims to The Times. It supplies no independent Estonian inspection, identified product or adopted ban; an official news roundup is one reporting chain. [RIA May 2025 f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Estonia%20RIA%20-%20May%202025%20bulletin%20repeats%20hidden%20inverter%20reporting.md)

### Official accounts and product-identification limits

- Dutch minister Hermans's July 2025 answers say investigators, methods, products and suppliers behind the reported hidden inverter modules were unknown and no other channel supplied them; affected Dutch/European use could not be established. RDI did no follow-up inverter-cybersecurity investigation in 2023–24, while Lithuanian-style access restrictions were still under consideration. [Hermans 2025 f1, f3–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Netherlands%20-%20Ministerial%20reply%20on%20alleged%20hidden%20inverter%20devices%20July%202025.md)

- Denmark’s minister acknowledged an unexpected component intercepted in screening before installation and declined a rollout moratorium. The exchange identifies neither an inverter, Chinese origin, radio function nor malicious intent. [Aagaard 2025 f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Denmark%20-%20Minister%20on%20unexpected%20energy%20equipment%20components%20May%202025.md)

- Green Power Denmark’s Christensen says suspicious components were found during pre-connection disassembly and had never joined the Danish energy system. He leaves sabotage uncertain and identifies no product type, manufacturer, origin or radio function. [Christensen 2025 f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Green%20Power%20Denmark%20-%20Unexpected%20imported%20components%20statement%20May%202025.md)

### National access restrictions and scoped threat guidance

- Lithuania’s law XIV-3092 restricts specified threat-jurisdiction access able to change power parameters or switch generation/storage above 100 kW. Adopted November 2024, it generally commenced May 1, 2025, with certain existing cohorts due to comply by May 1, 2026; this is a control-access restriction, without a fleet-compliance audit or wholesale replacement mandate. [Lithuania 2024 f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Lithuania%20Law%20XIV-3092%20-%20Remote%20control%20of%20generation%20and%20storage.md)

- NÚKIB’s August 2025 analysis gives a partner-estimated 95–99% Chinese-origin share for small Czech asymmetric inverters, not all solar equipment. It repeats prior Deye shutdown reporting and recommends diversification and legally assessed mitigations; it neither reports a hidden-radio teardown nor enacts a ban. [NÚKIB 2025 analysis f1–f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/NUKIB%20-%20Chinese%20inverters%20in%20small%20PV%20plants%20threat%20analysis%202025.md)

- NÚKIB’s September 2025 warning requires covered entities to treat specified China-linked data transfer and remote administration as a high threat. Its explainer includes PV inverters while explicitly rejecting an unconditional-ban interpretation; no universal removal deadline or covert-module discovery follows. [NÚKIB 2025 warning f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/NUKIB%20-%20Warning%20on%20China%20data%20transfer%20and%20remote%20administration%20September%202025.md)

- Congress enacted FY2024 NDAA section 154 on 22 December 2023, restricting DoD funds for specified batteries from 1 October 2027, with named producers/component scope and waiver authority. It was enacted but not yet operative on 18 October 2026 and does not ban private purchases or prove covert equipment. [US Congress f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/FY2024%20NDAA%20-%20Section%20154%20battery%20procurement%20restriction.md).
- The separate DHS battery proposal H.R.1166 passed the House in March 2025 but was only received/referred in the Senate; S.450 remained introduced/referred. Its proposed 1 October 2027 procurement start is conditional on enactment, unlike the enacted DoD provision. These battery measures predate the May covert-device allegation and do not themselves create an inverter ban. [US Congress f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Decoupling%20from%20Foreign%20Adversarial%20Battery%20Dependence%20Act%20-%202025%20bills.md).

## Views

- Powerlink's January 2026 investment case repeats Reuters/PV Magazine reporting when discussing hidden inverter/battery channels; no operator inspection or installed-device finding is disclosed. Its stronger discovery language and separate Forescout vulnerability discussion should not be counted as independent confirmation of covert hardware. [Powerlink 2026 f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Powerlink%20-%20Inverter%20allegations%20in%20cyber%20investment%20case%20January%202026.md)

- SolarPower Europe's Hemetsberger tells Publicover the suspicious Danish-import elements were not solar components and calls for investigations, software inventories and random verification. The May 2025 interview distinguishes that Danish case from US allegations and records recommendations rather than completed checks. [Publicover 2025 f1, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/SolarPower%20Europe%20-%20Danish%20finding%20clarification%20and%20cyber%20rules%20May%202025.md)

- Davidson and colleagues' SolarPower Europe/DNV report recommends jurisdictional limits on aggregated remote control, delayed firmware updates and end-to-end controls. Published in April 2025 before the hidden-device allegation, its commissioned scenario/model work and ENTSO-E model permission do not confirm later alleged implants. [Davidson et al. 2025 f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Solutions%20for%20PV%20Cyber%20Risks%20to%20Grid%20Stability%20-%20DNV%20SolarPower%20Europe%202025.md)

## Contradictions

## Key numbers

## Open questions

## Gaps

- Named product/component evidence, inspection methods, hardware function and independent replication distinguishing undocumented functionality from deliberate malicious access.
- Completed compliance and inspection records for the Lithuanian access restriction and Czech risk-management response, with declarations distinguished from verified removal of remote authority.
- The EU interim funding guidance, exceptions and transitions; completed solar assessments and their resulting adopted measures.
- Evidence connecting a legal restriction or recommended control to actual command rights, affected installations and measured security outcomes. Dated policy statements and vendor-origin estimates do not establish that chain.

## Sources
- [Lietuvos Respublikos elektros energetikos įstatymo Nr. VIII-1881 16, 22 ir 48² straipsnių pakeitimo ir Įstatymo papildymo 73³ straipsniu įstatymas](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Lithuania%20Law%20XIV-3092%20-%20Remote%20control%20of%20generation%20and%20storage.md) · tier 1 · legislation · 2024
- [Vragen van de leden Bontenbal en Boswijk (beiden CDA) aan de Ministers van Klimaat en Groene Groei en van Binnenlandse Zaken en Koninkrijksrelaties over het bericht dat Amerikaanse experts geheime communicatieapparatuur hebben aangetroffen in Chinese zonne-omvormers](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Netherlands%20-%20Ministerial%20reply%20on%20alleged%20hidden%20inverter%20devices%20July%202025.md) · tier 1 · testimony · 2025
- [VAROVÁNÍ](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/NUKIB%20-%20Warning%20on%20China%20data%20transfer%20and%20remote%20administration%20September%202025.md) · tier 1 · legislation · 2025
- [Decoupling from Foreign Adversarial Battery Dependence Act](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Decoupling%20from%20Foreign%20Adversarial%20Battery%20Dependence%20Act%20-%202025%20bills.md) · tier 1 · legislation · 2025

- [Folketingets forhandlinger, møde 102 — S1150 and S1151](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Denmark%20-%20Minister%20on%20unexpected%20energy%20equipment%20components%20May%202025.md) · tier 2 · testimony · 2025
- [Situation in cyberspace – May 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Estonia%20RIA%20-%20May%202025%20bulletin%20repeats%20hidden%20inverter%20reporting.md) · tier 3 · webpage
- [Strategic Roadmap for Digitalisation and AI in the Energy Sector](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/European%20Commission%20-%20Energy%20digitalisation%20roadmap%20inverter%20funding%20restriction%202026.md) · tier 2 · report · 2026
- [Answer to E-002219/2025: Risks linked to hidden communication modules in solar inverters](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/European%20Commission%20-%20Hidden%20inverter%20modules%20reply%20E-002219-2025.md) · tier 2 · webpage · 2025
- [Answer to P-001967/2025: Toolbox to restrict risky photovoltaic (PV) inverters from European electricity grid](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/European%20Commission%20-%20PV%20inverter%20toolbox%20reply%20P-001967-2025.md) · tier 3 · webpage · 2025
- [Ukendte komponenter i importeret elektronik minder os om, at trusler mod energisikkerheden kan gemme sig i det usynlige](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Green%20Power%20Denmark%20-%20Unexpected%20imported%20components%20statement%20May%202025.md) · tier 3 · post · 2025
- [Čínské střídače v malých fotovoltaických elektrárnách představují potenciální bezpečnostní hrozbu, od vzdálené manipulace a ohrožení elektroenergetické sítě po zneužití dat](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/NUKIB%20-%20Chinese%20inverters%20in%20small%20PV%20plants%20threat%20analysis%202025.md) · tier 2 · report · 2025
- [IT/OT Cyber Security Program Investment Case](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Powerlink%20-%20Inverter%20allegations%20in%20cyber%20investment%20case%20January%202026.md) · tier 3 · report · 2026
- [Sens. Rick Scott, Marsha Blackburn Call for Investigation into Communist China’s Potential Solar Power ‘Kill Switch’](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Scott%20Blackburn%20-%20Request%20to%20investigate%20Chinese%20grid%20components%20June%202025.md) · tier 3 · post · 2025
- [SolarPower Europe calls for tough cyber rules following Danish import probe](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/SolarPower%20Europe%20-%20Danish%20finding%20clarification%20and%20cyber%20rules%20May%202025.md) · tier 3 · article · 2025
- [Solutions for PV Cyber Risks to Grid Stability](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/Solutions%20for%20PV%20Cyber%20Risks%20to%20Grid%20Stability%20-%20DNV%20SolarPower%20Europe%202025.md) · tier 2 · report · 2025
- [National Defense Authorization Act for Fiscal Year 2024 — Section 154, Prohibition on Availability of Funds for Procurement of Certain Batteries](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/FY2024%20NDAA%20-%20Section%20154%20battery%20procurement%20restriction.md) · tier 3 · legislation · 2023