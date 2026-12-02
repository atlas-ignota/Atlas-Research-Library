---
type: source
kind: report
title: "Grid Incident in South-East Europe on 21 June 2024 — ICS Investigation Expert Panel Final Report"
author: ["ENTSO-E","ICS Investigation Expert Panel"]
issued: 2025-02-25
publisher: "ENTSO-E"
link: "https://eepublicdownloads.blob.core.windows.net/public-cdn-container/clean-documents/Publications/2024/entso-e_incident_report_240621_250225_02.pdf"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Grid Incident in South-East Europe on 21 June 2024 — ICS Investigation Expert Panel Final Report

**Provenance.** Official final report found through ENTSO-E's System Operations Reports index; the final report supersedes the interim report for this note. Read the management summary, restoration chapter, communication findings, disclaimer and recommendations; visually checked the load plots on pp. 126–127. No DOI/arXiv identifier shown.

**Who is behind it.** ENTSO-E's investigation panel includes affected and neighbouring transmission operators, ACER, national regulators and the RCC investigation subgroup. It has direct operational evidence but relies on operator submissions: "No audit has been made." (disclaimer, PDF p. 2). Findings concern this incident rather than a general restoration guarantee.

## Facts
- The event culminated in voltage collapse at about **12:24 on 21 June 2024**, using the report's **CET** clock label; Croatia was partly affected, Montenegro retained its northern network, while Bosnia-Herzegovina and nearly all Albania lost supply (§§3.1, 7.1, pp. 27–29, 118). The restoration method was "top-down" (p. 118), through surviving interconnections. **A first black-start unit is therefore not the relevant first-action milestone here.** As of 2025-02-20; original joint operator reconstruction. ^f1
- The first regional restoration action is recorded at **12:33**; load restoration across the affected TSOs completed "around 16 h" (p. 9). Relative to 12:24, these are **9 minutes** and approximately **3 h 36 min**, calculated here. The latter is a rounded operator-reported load endpoint, not a census of individual customers. As of 2025-02-20; original panel/TSO evidence. ^f2
- Transmission endpoints differ by area: HOPS central Dalmatia **14:04**, Dubrovnik **14:14**, Osijek **15:20**; NOSBiH important consumption transformers **14:18**; CGES Lastva transformers **13:49**; OST interconnections **12:59 and 13:06** (§7.5, p. 128). These occur **1h40 / 1h50 / 2h56; 1h54; 1h25; 35 / 42 minutes** after 12:24, respectively (calculations here). Returning consumption "depended on DSOs and network centres" (p. 128). They are not full-customer restoration timestamps. ^f3
- **Half of pre-disturbance national load: approximate graphical evidence only.** Figures 104–106, pp. 126–127, visually show Bosnia-Herzegovina crossing roughly half its pre-event 1.5–1.6 GW between **14:20 and 14:30** (about **1h56–2h06** after 12:24); Albania crossing roughly half its 1.1–1.2 GW between **12:40 and 12:50** (**16–26 min**); Montenegro crossing about half its roughly 0.4 GW between **13:29 and 13:38** (**1h05–1h14**). These are this reader's coarse bounds from the plots, **not exact measured threshold timestamps or half of interrupted load**. Croatia retained more than half its national load throughout Figure 103. Plot captions are "Consumption of NOSBiH", "Consumption of OST" and "Consumption of CGES". As of 2025-02-20; plots provided by operators, interpreted here. ^f4
- Recovery faced high voltage on "underloaded" long lines (p. 119): HOPS connected Zakučac at **13:02** and the Konjsko SVC at **13:05** to control it; a maintained 400-kV line initially required restoration through 220 kV (§7.2, pp. 119–120). The communication review separately says RCCs were not formally informed promptly (§4.3.5, p. 78); the report does not demonstrate a resulting restoration delay. As of 2025-02-20; original operational reconstruction. ^f5

## Views
- The panel recommends vegetation-control review, wider real-time observability, coordinated voltage-stability assessment, protection-setting review, tap-changer blocking where appropriate, reactive-power support and assessment of undervoltage load shedding (§9.2, pp. 134–137). These are recommendations with assigned owners/priorities, **not a completion ledger**. The statement on p. 134 that local improvements have been and will be implemented does not identify a completed change for each TSO. ^v1
- The panel considers communication, team organisation and coordination with neighbours central to restoration (§7.6, p. 128), reasoning from this successful interconnection-assisted recovery. No probabilistic confidence or performance under hostile controls is supplied. ^v2

## Summary
The investigation offers a short regional recovery with unusually useful separation of transmission and load endpoints. A voltage collapse affected four systems to different degrees; restoration used live neighbouring networks rather than building an isolated national system from black-start generators. The earliest stated restoration action was nine minutes after the rounded collapse time, and the report puts completion of load restoration at about 16:00.

Its detailed transmission endpoints are earlier and geographically uneven. Important Bosnian transformers were available at 14:18, while the Bosnian energy market reopened at 16:00. Montenegro's important consumption transformers were switched on at 13:49. Albania re-established interconnections at 12:59 and 13:06. These switching events cannot be substituted for the time distribution of customer reconnection.

The load curves support coarse half-of-pre-event-load estimates for the almost fully blacked-out systems, but no tabulated exact threshold times. For partially affected Croatia, half of national load was already retained; a half-of-lost-load calculation would be a different metric. The report's text says Montenegro lost approximately 70% of consumption, while the plotted instantaneous minimum appears substantially lower; do not combine those denominators into a precise restoration percentage.

## Key numbers
- 12:24 collapse reference; 12:33 first restoration action; around 16:00 all affected TSOs' load restoration (§1.7; §7).
- Separate transformer/interconnection endpoints and approximate plot-derived half-load bounds are in Facts f3–f4.

## Methods and limits
- Direct TSO reconstruction, event logs, simulations and load plots; underlying information not audited.
- Clock labels are preserved as CET rather than silently converted to local summer time.
- No first-black-start timestamp, exact regional half-load crossing, or all-customer completion census; recommendations are not proof of implementation.
