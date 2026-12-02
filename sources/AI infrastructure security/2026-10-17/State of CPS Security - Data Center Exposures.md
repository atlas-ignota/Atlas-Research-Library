---
type: "source"
kind: "report"
title: "State of CPS Security: Data Center Exposures"
author: ["Claroty Team82"]
issued: "2026-07-29"
publisher: "Claroty"
link: "https://www.claroty.com/resources/reports/state-of-cps-security-data-center-exposures"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Datacentre power and cooling management vulnerabilities"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# State of CPS Security: Data Center Exposures

**Provenance.** Original Team82 asset-exposure study, found while following UPS-control vulnerability research. The PDF credits Team82; the July 29, 2026 date comes from [Claroty’s release](https://claroty.com/press-releases/new-research-from-clarotys-team82-reveals-highly-accessible-exposures-in-data-center-cps-ecosystems). Read complete PDF text; table labels/counts checked against rendered pages.

**Who is behind it.** Claroty’s CPS-security research team, analyzing assets visible through the vendor’s work. Claroty sells inventory, segmentation, access and exposure management. Unnamed large-facility cohort; no reproducible sample-selection or measurement-window detail is supplied. Page 6 repeats Vecert/Killnet claims rather than independently confirming an attack.

## Facts

- The total cohort is 750,805 assets, including 174,577 infrastructure assets (p.9, Internet-Exposed Data Center Assets). The executive summary describes “analysis of 750,000+ CPS assets” (p.4). As of July 2026 publication; original vendor dataset, not a global census of all data centres. ^f1
- One-hop reachability is conditioned on an initial foothold: “after having gained a foothold inside the data center” (p.3). Page 8 describes the risk as “outbound-dependent”; 32,157 of 174,577 infrastructure assets are in its one-hop category (p.8). As of July 2026; vendor network-adjacency classification, not observed compromise or verified exploit execution. ^f2
- The PDU panel reports 6,486 total, 14 “Internet-Exposed Devices”, and 2,668 “Devices One Hop from Internet Exposed System”, labeled 41%; the HVAC panel reports 3,695 total, one directly exposed and 1,204 one hop, labeled 33% (p.10). As of July 2026; original counts, visually checked panel alignment. The summary’s HVAC 32% differs from the detailed 33%. ^f3
- The UPS panel reports 16,057 total, 86 “Internet-Exposed Devices”, 101 “Devices Containing KEVs”, 86% insecure protocols and 23% outdated firmware (p.13). As of July 2026; original classifications, visually checked. A KEV present on a device does not establish exploitation of that device. ^f4
- The later BMS panel reports 66,395 total, 369 directly exposed, 800 containing KEVs, 88% insecure protocols and 40% outdated firmware (p.15). Its label is “Percentage of Devices Communicating over Insecure Protocols”. As of July 2026; original classifications, visually checked. This is a different unexplained denominator from the 39,335 BMS in the one-hop panel (p.11). ^f5
- The report gives infrastructure exposure as “0.4%” and “993 out of 174,577” (p.9). As of July 2026; exact source figures, internally inconsistent: the supplied counts calculate to approximately 0.57%. Do not silently substitute or cite the percentage as arithmetically validated. ^f6

## Views

- Team82 recommends mapping internal communication paths, separating facility systems, hardening BMS and detecting lateral activity (pp.16–18). Its reasoning is that limited direct internet exposure does not protect assets reachable from a compromised intermediary; no controlled intervention effect is measured. ^v1
- Team82 argues redundant hardware can share the same exploitable exposure (p.3). This is a common-mode security hypothesis, not evidence that the surveyed backup systems were actually exploited together. ^v2

## Summary

This unusually direct data-centre study separates direct internet exposure from internal adjacency to a system with a risky internet connection. Its sample includes IT, IoT, OT and facility-infrastructure assets. Direct exposure of power and cooling assets is sparse within the observed cohort, but internal communication creates additional possible routes after an attacker acquires a foothold. The PDU and HVAC panels show substantially more one-hop assets than directly exposed assets.

The second analysis classifies vulnerable or legacy device populations. Its UPS panel finds 86 directly exposed devices among 16,057 and 101 carrying known-exploited vulnerabilities. This is not evidence that those 101 devices were exploited, that the exposed devices are the same 101, or that all are directly capable of switching a complete facility’s power. BMS and power-monitoring denominators change between sections without explanation. Summary/detailed HVAC percentages also differ, and one aggregate exposure percentage does not match its counts.

The report therefore contributes concrete vendor-observed exposure evidence, with useful limits. It does not give a representative global prevalence estimate, demonstrated lateral exploits across these sites, outage rates or equipment-destruction counts. Its sensational real-attack example repeats third-party allegations and is not counted here as independently confirmed sabotage.

## Key numbers

| Panel | Total | Direct internet exposure | One hop |
|---|---:|---:|---:|
| PDU, p.10 | 6,486 | 14 | 2,668 (41%) |
| HVAC, p.10 | 3,695 | 1 | 1,204 (33% in detailed panel) |
| UPS, p.13 | 16,057 | 86 | Not supplied in this panel |

## Methods and limits

- Original vendor inventory/network analysis; unspecified facility count, collection dates, population selection and exact detection/firmware-validation rules.
- Visual panel verification prevents flattened-text column shifts. It cannot resolve the report’s genuine denominator/arithmetic inconsistencies.
- BACnet/Modbus risk claims concern legacy implementations; the existence of secured protocol variants is not evaluated.
