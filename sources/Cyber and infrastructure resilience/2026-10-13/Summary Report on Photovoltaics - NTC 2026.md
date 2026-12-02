---
type: source
kind: report
title: "Summary Report on Photovoltaics"
author: ["National Test Institute for Cybersecurity NTC"]
issued: 2026-09-17
publisher: "National Test Institute for Cybersecurity NTC"
link: "https://en.ntc.swiss/hubfs/20260917-ntc-summary-report-photovoltaics.pdf"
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

# Summary Report on Photovoltaics

**Provenance.** Read the official 42-page English report, particularly executive findings and §§5.3.1–5.3.5. Found through the institute's September announcement.

**Who is behind it.** Swiss independent testing institute. NTC supplied testing and substantial funding; energy-sector partners and SwissEnergy contributed. Products were procured through ordinary customer channels, not selected for testing by manufacturers. Product identities are withheld.

## Facts

- Seven inverters and four energy-management systems from eight manufacturers yielded over 50 findings, including seven critical and six high. "Four devices could be completely taken over." (executive summary, p.5). Original testing over roughly a year, reported September 2026. ^f1
- Local findings "require access to the local network" (§5.3.2, p.21). Six findings were scalable; five involved externally reachable manufacturer-cloud interfaces (§5.1, p.18). Original assessment, September 2026; cloud internals were not deeply tested for legal reasons. ^f2
- NTC found "no evidence of deliberately built-in backdoors" or hidden undocumented communication components (§5.3.5, p.22). Original negative finding in the sample, September 2026; permanent damage was not tested (§5.3.4, p.21). ^f3

## Views

- NTC judges central platforms and exposed local control to create consequential dependencies, and recommends factory control locks for grid-relevant functions, network separation and manufacturer accountability. It treats hardware safety barriers as a further question; no observed fleet blackout. ^v1

## Summary

The report provides current direct evidence of control weaknesses in household PV and energy-management products. Some findings allow complete local takeover; others involve central services with the potential to reach many installations. It makes the distinction between local access and scalable platform exposure explicit.

The evidence supports a threat through ordinary management paths even while failing to substantiate deliberately hidden communication hardware. Modbus access may be disabled initially but activated for energy-management integration. An insecure household device or controller can then place the inverter within reach without the inverter itself being publicly exposed.

The assessment also preserves an important physical limit: root privilege does not prove that a request defeats every electrical protection. The researchers did not perform permanent-damage tests. Common control authority, grid disturbance and destroyed hardware therefore need separate evidence.

The sample was deliberately investigated rather than randomly sampled across the market. Severity counts are findings, not affected-fleet percentages; product identities and some technical detail are withheld during disclosure. Some important fixes were unfinished at publication. A utility resilience pilot should obtain evidence about current firmware, local control locks, independent safety functions and trusted recovery for its actual installed equipment.

## Key numbers

- 11 products / 8 manufacturers; >50 findings, 7 critical and 6 high; 4 complete takeovers: f1.
- 6 scalable findings, 5 at vendor-cloud interfaces: f2.
- No tested permanent-damage outcome: f3.

## Methods and limits

Product/interface testing with coordinated disclosure; limited cloud access and anonymized devices. No grid-scale manipulation experiment, representative prevalence estimate or validated months-long outage scenario.
