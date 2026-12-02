---
type: topic
title: "Electric-grid cyber incident reporting and observed impacts"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6 (Codex; serving variant not exposed)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Electric-grid cyber incident reporting and observed impacts

**Scope.** NERC CIP-008, E-ISAC and OE-417 reporting thresholds, received reports, incident classifications and recorded operational effects. [[Near-miss and incident sharing among infrastructure operators]] covers sharing and learning; [[Cyber incident notification clocks and enforcement]] covers notification duties across sectors. The April 2022 Ukraine record preserves disputed reported impacts, with affected IT and electricity-supply outcomes treated separately.

**Read this first.** This organizes existing source notes and preserves their original reading, edition, attribution and verification limits. The organizer did not recheck primary publications or reproduce experiments.

## Overview

- **CIP-008-6 exempts entities without high- or medium-impact BES Cyber Systems, bounding its reporting population.** [CIP-008-6 — Cyber Security — Incident Reporting and Response Planning f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/CIP-008-6%20-%20Cyber%20incident%20reporting%20scope%20and%20clocks.md)

- **NERC reports one blocked attempt for calendar 2025 with no reported operational or bulk-system reliability impact.** [Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NERC%20CIP-008-6%20annual%20cyber%20incident%20report%20-%202025.md)

- **E-ISAC counts 968 cyber shares in 2023; those shares are not deduplicated grid incidents.** [2023 E-ISAC End-of-Year Report f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/2023%20E-ISAC%20End-of-Year%20Report.md)

## Facts

### Reporting populations, classification and ascertainment

- **Electricity Information Sharing and Analysis Center.** Page 5 lists 968 total "2023 Cyber Shares from Member and Partner Organizations": 240 vulnerability, 254 phishing, 123 third-party ransomware, 110 DDoS and 241 other. Categories sum to 968; this measures shares, not deduplicated incidents or outages. Original program activity statistics for 2023. [2023 E-ISAC End-of-Year Report f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/2023%20E-ISAC%20End-of-Year%20Report.md)

- **Golan et al.** The authors analyze 2,286 OE-417 records for 2012–2021 and group Event Types into 46 categories (§II.A, PDF p.3). Exact fragment: "2,286 incidents". This is original analysis of DOE administrative data; Alert Criteria are available only from 2015 in their input. [Mapping Disruption Sources in the Power Grid and Implications for Resilience f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Mapping%20Disruption%20Sources%20in%20the%20Power%20Grid%20and%20Implications%20for%20Resilience.md)

- **U.S. Department of Energy.** Native worksheets distinguish "Event Type" and, from 2015 in these files, "Alert Criteria". For 2019, neither event type contains cyber, but two alert-criterion rows do, including the March 5 sPower interruption (Sheet1 rows 55,187). Original DOE public records, snapshot October 16, 2026; the explicit annual counts below are Library calculations over these cells. [Electric Disturbance Events (OE-417) Annual Summaries f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/DOE-417%20annual%20summaries%20-%20Cyber%20report%20counts%202002-2025.md)

- **U.S. Government Accountability Office.** Energy and transportation officials said they "generally do not collect data directly" on numbers of reported ransomware incidents and impacts (printed p.27). GAO repeats officials' descriptions as of its 2024 review. Energy is broader than the electricity grid. [Critical Infrastructure Protection: Agencies Need to Enhance Oversight of Ransomware Practices and Assess Federal Support f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Ransomware%20reporting%20gaps%20-%20GAO-24-106221.md)

- **North American Electric Reliability Corporation.** Entities with no high- or medium-impact BES Cyber Systems are exempt under §4.2.3.5 (p.3). Cyber assets associated with communications networks/data links between discrete electronic security perimeters are also exempt under §4.2.3.2 (p.2). Exact scope fragment: "High Impact or Medium Impact BES Cyber Systems". Original standard, U.S. effective January 1, 2021. [CIP-008-6 — Cyber Security — Incident Reporting and Response Planning f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/CIP-008-6%20-%20Cyber%20incident%20reporting%20scope%20and%20clocks.md)

- **North American Electric Reliability Corporation.** The study uses compliance engagements, monitoring/enforcement data, four regional audit questions and voluntary engagement with "approximately 30 registered entities" (p.1, Approach). Original method, as of June 27, 2022; no random sampling frame or response-rate denominator is given. [CIP-008-6 Effectiveness Study Summary: Assessment of Cyber Security Incident Reporting and Response f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/CIP-008-6%20Effectiveness%20Study%20Summary%20-%20Reporting%20thresholds.md)

### Annual received reports and scoped reliability outcomes

- **North American Electric Reliability Corporation.** Entities "submitted three CIP-008-6 reports" (printed p.3): one each in NPCC, SERC and WECC. Original calendar-2023 received-report compilation, issued March 21, 2024. [Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NERC%20CIP-008-6%20annual%20cyber%20incident%20report%20-%202023.md)

- **North American Electric Reliability Corporation.** NERC reports "no reportable cyber security incidents that resulted in a loss of load" under CIP-008-5 during 2020 (p.72). Original reported-outcome compilation, published 2021. This wording does not independently establish zero total reports. [2021 State of Reliability f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/State%20of%20Reliability%202021%20-%20Cyber%20load-loss%20metric%20and%20SolarWinds.md)

- **North American Electric Reliability Corporation.** E-ISAC received eight CIP-008-6 reports in 2022, without reported BCS compromise or BPS/distribution operational impairment (pp.65–66). Exact fragment: "eight CIP-008-6 reports". Original compilation, same underlying reports as the calendar-2022 filing. [2023 State of Reliability: Technical Assessment of 2022 Bulk Power System Performance f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/State%20of%20Reliability%202023%20-%20Cyber%20reports%20and%20EMS%20visibility%20losses.md)

- **North American Electric Reliability Corporation.** For January–December 2021, entities submitted "two CIP-008-6 reports" (printed p.4). NERC classifies both as unsuccessful attempts; p.5 reports no successful Cyber Security Incidents under this collection. Original received-report compilation, issued March 21, 2022. [Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NERC%20CIP-008-6%20annual%20cyber%20incident%20report%20-%202021.md)

- **North American Electric Reliability Corporation.** NERC reports no Reportable Cyber Security Incidents in 2015 or 2016 (Appendix G, p.188), hence no associated load loss. Exact fragment: "no reportable cyber security incidents during 2015 and 2016". Original E-ISAC compilation under CIP-008-5, published June 2017. [State of Reliability 2017 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/State%20of%20Reliability%202017%20-%20Cyber%20report%20threshold%20and%20zero%20counts.md)

- **North American Electric Reliability Corporation.** One SERC entity reported "one attempt to compromise" during 2025 (printed p.3). Port scans from one IP addressed multiple external interfaces; perimeter controls blocked access (pp.3–4). NERC reports no medium-impact BCS access, operational impact or BPS reliability impact (p.4). Original received-report summary, issued March 20, 2026. [Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NERC%20CIP-008-6%20annual%20cyber%20incident%20report%20-%202025.md)

- **North American Electric Reliability Corporation.** Entities "submitted eight CIP-008-6 reports" for calendar 2022 (printed p.4): four WECC, two MRO and two Texas RE. Original received-report compilation, issued March 20, 2023. [Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NERC%20CIP-008-6%20annual%20cyber%20incident%20report%20-%202022.md)

- **North American Electric Reliability Corporation.** Three CIP-008-6 reports arrived for calendar 2024, one each from NPCC, RF and WECC (printed p.3). Exact fragment: "submitted three CIP-008-6 reports". All were categorized as attempts, with no Reportable Cyber Security Incidents (p.6). Original count and classification, issued March 21, 2025. [Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NERC%20CIP-008-6%20annual%20cyber%20incident%20report%20-%202024.md)

### The sPower communications-loss case and filing chronology

- **Tarduogno.** Email subject/date identify a March 8, 2019 follow-up on sPower's firewall denial of service; it names Cisco as vendor (p.1). It records known-vulnerability diagnosis and corrective firmware testing/deployment. Original DOE record of company/vendor information, not released forensic logs. [Follow-Up on Denial of Service Incident f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Follow-Up%20on%20Denial%20of%20Service%20Incident%20-%20DOE%20March%202019.md)

- **sPower.** Final submission is dated March 9, 2019, 12:53 p.m.; event interval is March 5, 09:12–18:57 Mountain (final pp.1,3). California Kern/Los Angeles, Utah Salt Lake and Wyoming Converse Counties are named (p.3). Original company report, final filing date. [Electric Emergency Incident and Disturbance Report: sPower, March 5, 2019 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/sPower%20March%202019%20cyber%20event%20-%20OE-417%20FOIA%20reports.md)

### April 2022 Ukraine attempt and disputed impact

- Ukraine's April 2022 SSSCIP briefing quotes Viktor Zhora saying no signs of power outages were detected, while part of the IT infrastructure had already been affected. The government outcome claim does not independently establish continuous supply for every customer. [SSSCIP 2022 f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/April%202022%20grid%20attempt%20containment%20and%20sensors%20-%20SSSCIP%20briefing.md)
- Andy Greenberg's April 12, 2022 interview reports Zhora saying the attempt did not affect electricity provision and calling a contrary private document preliminary. This preserves the official denial without access to the underlying private evidence. [Greenberg 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/April%202022%20grid%20attempt%20denial%20-%20Zhora%20to%20WIRED.md)
- MIT Technology Review reports an unavailable private document alleging temporary shutdown of nine substations and multiple attempts. Its linkage to the April 8 attack is explicitly unresolved, and the updated article records Zhora's rejection of that preliminary account. [O'Neill 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/April%202022%20grid%20attempt%20disputed%20preliminary%20report%20-%20MIT%20Technology%20Review.md)
- CERT-UA's April 12, 2022 advisory says responders prevented the malicious plan targeting substations and enterprise systems. It does not quantify pre-existing IT damage or independently measure customer supply; the advisory bounds initial compromise no later than February. [CERT-UA 2022 f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/April%202022%20Sandworm%20energy%20attack%20-%20CERT-UA%204435.md)

- Wright reports ESET was called on April 8 to analyze CERT-UA's discovery; request date is distinct from first alert. [Wright 2022 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Industroyer2%20detection%20and%20ESET%20call-in%20-%20Black%20Hat%20reporting.md)
- Forbes Ukraine's Vinnytsiaoblenergo identification relies on unnamed market sources while Zhora declined to name the utility; the identity remains provisional. [Forbes Ukraine f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Industroyer2%20utility%20identity%20and%20manual%20IT%20recovery%20-%20Forbes%20Ukraine.md)

### October 2022 Ukraine attack and restoration-reporting limits

- Zhora's November 2023 interview says the October attack was quickly mitigated while declining investigative detail; it provides no detector, elapsed restoration time or procedure. [Zhora interview f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/October%202022%20grid%20attack%20and%20later%20preparedness%20-%20Zhora%20interview.md)
- Greenberg attributes a two-day post-attack investigation and an IT-to-ICS bridge finding to Zhora; two days is investigation duration rather than outage duration. [Greenberg 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/October%202022%20grid%20investigation%20-%20Zhora%20statement%20to%20WIRED.md)
- Dragos says it cannot confirm the October 2022 attack's power-interruption success; its chronology derives from Mandiant, and uncertainty is not evidence of no outage. [Dragos 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/October%202022%20MicroSCADA%20attack%20-%20Dragos%20independent-confirmation%20limits.md)
- CyberScoop repeats Mandiant's less-than-one-day outage estimate for October 10, 2022, without utility confirmation, customer denominator or exact completion timestamp. [CyberScoop 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/October%202022%20Ukraine%20grid%20outage%20duration%20-%20CyberScoop%20interview.md)
- Hitachi's response repeats Mandiant's finding that the victim used an end-of-life version with SCIL-API enabled; this is a dependent vendor account. [Hitachi PSIRT 2023 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/MicroSCADA%20attack%20response%20and%20older%20defaults%20-%20Hitachi%201KPU000029.md)

- Mandiant reports October 10, 2022 execution through a hypervisor, mounted ISO and native SCIL utility, with a power outage; the commands were unrecoverable and breaker opening was inferred. Its October 12 IT-wiping event did not affect the hypervisor or SCADA VM. [Proska et al. 2023 f3–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Sandworm%20MicroSCADA%20power%20disruption%20-%20Mandiant%20November%202023.md)

## Views

## Contradictions

Differences in populations, periods and outcome definitions remain attached to the cited records; no pooled effect or failure rate is inferred.

## Key numbers

Numbers appear with their source-specific population and endpoint in Facts and Views.

## Open questions

No directly matching existing Q-note was identified in the shared knowledge filename search. The research needs in Gaps remain open.

## Gaps

Received reports do not enumerate all attempted or successful compromises. Different reporting editions, covered systems, shares, events and load-loss endpoints must remain separate; confidential underlying case details constrain verification.

## Sources

- [Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NERC%20CIP-008-6%20annual%20cyber%20incident%20report%20-%202022.md) · tier 1 · report · 2023
- [Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NERC%20CIP-008-6%20annual%20cyber%20incident%20report%20-%202024.md) · tier 1 · report · 2025
- [Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NERC%20CIP-008-6%20annual%20cyber%20incident%20report%20-%202025.md) · tier 1 · report · 2026
- [CIP-008-6 — Cyber Security — Incident Reporting and Response Planning](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/CIP-008-6%20-%20Cyber%20incident%20reporting%20scope%20and%20clocks.md) · tier 1 · standard · 2019
- [CIP-008-6 Effectiveness Study Summary: Assessment of Cyber Security Incident Reporting and Response](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/CIP-008-6%20Effectiveness%20Study%20Summary%20-%20Reporting%20thresholds.md) · tier 1 · report · 2022
- [Critical Infrastructure Protection: Agencies Need to Enhance Oversight of Ransomware Practices and Assess Federal Support](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Ransomware%20reporting%20gaps%20-%20GAO-24-106221.md) · tier 1 · report · 2024
- [Electric Disturbance Events (OE-417) Annual Summaries](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/DOE-417%20annual%20summaries%20-%20Cyber%20report%20counts%202002-2025.md) · tier 1 · dataset · undated
- [Electric Emergency Incident and Disturbance Report: sPower, March 5, 2019](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/sPower%20March%202019%20cyber%20event%20-%20OE-417%20FOIA%20reports.md) · tier 1 · report · 2019
- [Russian hackers attempted to cut electricity supply to many Ukrainians](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/April%202022%20grid%20attempt%20containment%20and%20sensors%20-%20SSSCIP%20briefing.md) · tier 1 · article · 2022
- [Кібератака групи Sandworm (UAC-0082) на об’єкти енергетики України з використанням шкідливих програм INDUSTROYER2 та CADDYWIPER (CERT-UA#4435)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/April%202022%20Sandworm%20energy%20attack%20-%20CERT-UA%204435.md) · tier 1 · report · 2022
- [2023 E-ISAC End-of-Year Report](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/2023%20E-ISAC%20End-of-Year%20Report.md) · tier 2 · report · undated
- [2023 State of Reliability: Technical Assessment of 2022 Bulk Power System Performance](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/State%20of%20Reliability%202023%20-%20Cyber%20reports%20and%20EMS%20visibility%20losses.md) · tier 2 · report · 2023
- [Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NERC%20CIP-008-6%20annual%20cyber%20incident%20report%20-%202021.md) · tier 2 · report · 2022
- [Annual Report of the North American Electric Reliability Corporation on Cyber Security Incidents](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/NERC%20CIP-008-6%20annual%20cyber%20incident%20report%20-%202023.md) · tier 2 · report · 2024
- [Follow-Up on Denial of Service Incident](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Follow-Up%20on%20Denial%20of%20Service%20Incident%20-%20DOE%20March%202019.md) · tier 2 · report · 2019
- [Mapping Disruption Sources in the Power Grid and Implications for Resilience](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/Mapping%20Disruption%20Sources%20in%20the%20Power%20Grid%20and%20Implications%20for%20Resilience.md) · tier 2 · paper · 2022
- [2021 State of Reliability](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/State%20of%20Reliability%202021%20-%20Cyber%20load-loss%20metric%20and%20SolarWinds.md) · tier 3 · report · 2021
- [Russia's Sandworm Hackers Attempted a Third Blackout in Ukraine](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/April%202022%20grid%20attempt%20denial%20-%20Zhora%20to%20WIRED.md) · tier 3 · article · 2022
- [Russian hackers tried to bring down Ukraine’s power grid to help the invasion](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/April%202022%20grid%20attempt%20disputed%20preliminary%20report%20-%20MIT%20Technology%20Review.md) · tier 3 · article · 2022
- [State of Reliability 2017](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/State%20of%20Reliability%202017%20-%20Cyber%20report%20threshold%20and%20zero%20counts.md) · tier 3 · report · 2017
- [Industroyer2: How Ukraine avoided another blackout attack](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Industroyer2%20detection%20and%20ESET%20call-in%20-%20Black%20Hat%20reporting.md) · tier 2 · article · 2022
- [Російські хакери із ГРУ спробували залишити без світла Вінницьку область, як у 2016 році Київ. Чому їм не вдалося](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Industroyer2%20utility%20identity%20and%20manual%20IT%20recovery%20-%20Forbes%20Ukraine.md) · tier 2 · article · 2022
- [Mandiant Blog Publication: Sandworm Disrupts Power in Ukraine Using a Novel Attack Against Operational Technology](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/MicroSCADA%20attack%20response%20and%20older%20defaults%20-%20Hitachi%201KPU000029.md) · tier 3 · report · 2023
- [In recent interview, ousted Ukrainian cyber official spoke about new Russian attacks, long-term plans](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/October%202022%20grid%20attack%20and%20later%20preparedness%20-%20Zhora%20interview.md) · tier 2 · article · 2023
- [Sandworm Hackers Caused Another Blackout in Ukraine—During a Missile Strike](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/October%202022%20grid%20investigation%20-%20Zhora%20statement%20to%20WIRED.md) · tier 3 · article · 2023
- [ELECTRUM Targeted Ukrainian Electric Entity Using Custom Tools and CaddyWiper Malware, October 2022](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/October%202022%20MicroSCADA%20attack%20-%20Dragos%20independent-confirmation%20limits.md) · tier 3 · post · 2023
- [Russian hackers disrupted Ukrainian electrical grid last year](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/October%202022%20Ukraine%20grid%20outage%20duration%20-%20CyberScoop%20interview.md) · tier 3 · article · 2023
- [Sandworm Disrupts Power in Ukraine Using a Novel Attack Against Operational Technology](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Sandworm%20MicroSCADA%20power%20disruption%20-%20Mandiant%20November%202023.md) · tier 2 · post · 2023
