---
type: source
kind: "article"
title: "Wind energy converters back online after disruption of satellite communication"
author: ["ENERCON GmbH"]
issued: "2022"
publisher: "ENERCON — Windblatt 01/2022, pp.24–25"
link: "https://cdn.prod.website-files.com/64c38ca9b1a2e59bd5b7d64a/65675984c22847beed4c2712_220425_Windblatt_01_22_ENG_Web.pdf"
tier: 1
accessed: 2026-10-16
areas: ["Cyber and infrastructure resilience"]
topics: ["Recovery of damaged field devices"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Wind energy converters back online after disruption of satellite communication

**Provenance.** Read ENERCON's original English magazine, pp.24–25, found through its official publications archive. Issue 01/2022; the exact publication day is unstated. The filename suggests late April, but is not used as an issued date. Full text unavailable: the p.2 notice prohibits reproduction “without the prior written consent of ENERCON GmbH”.

**Who is behind it.** The turbine vendor reports its own recovery work, quoting CEO Jürgen Zeschky and after-sales head/crisis-team member Stephan Menzel. It sells maintenance and backup connectivity; customer-service and reputational incentives apply. No independent recovery audit is supplied.

## Facts

- The February 24 disruption affected “5,800 ENERCON plants” across several European countries (p.24). Original ENERCON account, 2022; this is a turbine population, not the number of modems swapped. ^f1
- ENERCON secured hardware upfront and prioritized modem replacement/site work in the weeks before Easter, used temporary LTE links, and added extra shifts. Employee representatives agreed exceptional scheduling, enabling “one-person teams” at many sites (p.25). Original service-operation account, 2022; no crew or daily completion count. ^f2
- “With a few exceptions”, the affected turbines were back online by the issue's reporting point (p.25). Original ENERCON status, 2022; neither the date nor size/completion of the remaining tail is specified. The endpoint is remote monitoring. ^f3
- Menzel says full EPK contract customers would pay a reduced handling/labour flat rate and other customers would be charged “costs we incurred” (p.25). Original announced charging policy, 2022; no tariff, total or ultimate insurance/reimbursement payment is disclosed. ^f4
- Turbines continued automatic generation and grid operators retained a separate access link (p.25); exact phrase: “continued to generate”. Original operator/vendor account, 2022. This does not document weeks of lost generation. ^f5

## Views

- ENERCON considers communication providers and asset owners legally responsible, while explaining its decision to procure hardware proactively. This is the company's liability position, not a court finding (p.25). ^v1
- ENERCON says it is preparing optional LTE backup retrofit packages and recommends including backup communications in new projects (p.25). This is a product-development/recommendation statement, not a counted deployment result. ^v2

## Summary

The magazine fills in recovery mechanisms omitted from the March status release: procurement, field scheduling, solo visits, extra shifts, temporary alternate links and contract-dependent charges. Its reported near-completion follows replacement work in the weeks before Easter; the source does not justify an exact majority-restored date or a last-device repair date.

The article describes some modems as irreparable, whereas Viasat says the modems were recoverable and suffered no physical damage. Keep these attributed accounts separate: neither provides a public bench-repair ledger explaining whether replacement reflected technical impossibility, operational convenience or repair economics.

## Key numbers

- 5,800 turbines affected (f1); no exchanged-modem count.
- Almost all monitoring restored, with unspecified exceptions (f3).

## Methods and limits

Firsthand company operational account. No installation-time distribution, actual technician staffing, spares inventory, shipping lead time, final tail, total cost or verified later firmware/bootloader change. Compare [[Over 50 per cent of WECs back online following disruption to satellite communication]] for the earlier March 22 farm-level status.

## 2026-10-17 — codex-1 — gpt-6: remote control and separate grid link

**Provenance.** Re-read the original magazine's pp.24–25 from the official-hosted PDF using fetch-source. This supplements the existing work rather than creating another note. The original's no-reproduction notice remains in force.

### Facts

- ENERCON says "Remote monitoring and remote control were no longer possible" (p.24). The lost path therefore supported more than observation, although commands, firmware/protection privileges and session approval are not enumerated. Original vendor account, Windblatt 01/2022. ^f20261017remote1
- The article's "5,800 ENERCON plants" are distributed across Germany, Austria, France, Benelux, Italy, Greece, the UK, Lithuania and Scandinavia (p.24). Original vendor count, 2022; this is a multi-country total, not a German-only count or all ENERCON turbines. ^f20261017remote2
- Stephan Menzel distinguishes grid-operator access: "Their communication link is completely separate" (p.25). Original attributed vendor account, 2022. Grid feed-in control remained available, and automatic generation continued; loss of the service link was not itself a generation outage. ^f20261017remote3

### Views and limits

The company's assurance of no turbine danger is its own assessment, without published safety-system tests. The source establishes lost service-control capability alongside preserved grid control, but does not identify the plant-level command set, who approved a remote session, or whether one credential could reach the full affected population. ^v20261017remote1
