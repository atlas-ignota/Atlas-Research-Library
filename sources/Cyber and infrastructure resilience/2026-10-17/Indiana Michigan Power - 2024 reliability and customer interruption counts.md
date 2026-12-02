---
type: source
kind: report
title: "Indiana Michigan Power Company's 2024 Annual Reliability and Power Quality Report"
author: ["Indiana Michigan Power Company"]
issued: 2025-03-17
publisher: "Michigan Public Service Commission, Case U-12270"
link: "https://mi-psc.my.site.com/sfc/servlet.shepherd/version/download/068cs00000fe812AAA"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electricity outage duration and restoration measurement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Indiana Michigan Power Company's 2024 Annual Reliability and Power Quality Report

**Provenance.** Utility's original March 17, 2025 filing in Michigan Case U-12270, found through CELID searches. Read the report and Exhibit 1; visually checked physical PDF p.8, Exhibit 1 p.3, because extracted table values shift under adjacent CEMI headings. Search metadata calls this an Excel draft; the actual document is a nine-page PDF filing.

**Who is behind it.** Indiana Michigan Power reports its own reliability and compliance to the MPSC. It has incentives to demonstrate performance and justify investment; these are official utility returns, not an independent audit of meter timestamps.

## Facts

- The 2024 CELID8hours entry is "25,757" (Exhibit 1 p.3, physical PDF p.8). Original utility reporting for 2024; the entry is a whole-number customer count despite template instructions asking for percentages. ^f1
- The CELID24hours entry is "2,414" (same table and page). Original utility reporting for 2024; customers with a qualifying single interruption, not the annual sum of shorter interruptions. ^f2
- The CELID48hours entry is "24" (same table and page). Original utility reporting for 2024. The nested metrics can include the same customer across thresholds. ^f3
- The form requires "CELID Single Interruption Duration" and all-conditions reporting (Exhibit 1 p.3, note 6). Original instructions reproduced in the filing, as of March 2025. Two nine-hour interruptions count once in CELID8; a 30-hour interruption qualifies for both CELID8 and CELID24. ^f4
- CEMI4 is reported as "21,310" customers and 16.14% of customers served (Exhibit 1 p.1; matching CEMI4 entry on p.3). Original 2024 return; at least four sustained interruptions during the year, including major conditions. ^f5
- The form excludes "loss of supply from another utility" and outages on customer-owned facilities from IEEE reliability indices (Exhibit 1 p.3, final footnote). Original scope instruction, March 2025. Thus all conditions is not all physical causes of customer power loss. ^f6

## Views

- I&M links corrective work to its 2023–2027 distribution plan and prioritizes fewer outages and shorter durations (Exhibit 1 p.1). This is the utility's investment rationale, not a demonstrated causal evaluation. ^v1

## Summary

This compact annual return is a useful observed counterpart to [[Michigan electric service quality rules - Customer interruption reporting 2023]]. Its customer-level tail entries are 25,757 at eight hours, 2,414 at 24 hours and 24 at 48 hours, using single-interruption CELID. The form instructs utilities to avoid counting the same customer repeatedly within one threshold, while permitting overlap between thresholds.

An important presentation defect is that the CELID and CEMI template requests percentages, but I&M fills the corresponding cells with whole-number counts. Exhibit 1 p.1 corroborates the CEMI4 count and percentage explicitly. The note preserves the CELID entries as reported and does not convert them to percentages using an inferred denominator.

The CEMI series on p.3 should not be treated as mutually exclusive bins: the four-or-more count is the same 21,310 reported on p.1. These frequency measures concern the year's interruptions; they do not tell how many of those customers crossed 24 or 48 hours.

The nearby system-average table has separate all-conditions and MED-excluded columns. The customer-level form instructions specify all conditions. This retains severe-weather exposure, but the final footnote still excludes upstream loss of supply from another utility and customer-owned facilities. Consequently, this is a distribution utility's defined reliability population, not a complete record of every cause of loss of electricity at the premises.

## Key numbers

| Metric, 2024 | Reported customers | Qualification |
|---|---:|---|
| CELID8hours | 25,757 | Single interruption longer than eight hours |
| CELID24hours | 2,414 | Single interruption longer than 24 hours |
| CELID48hours | 24 | Single interruption longer than 48 hours |
| CEMI4 | 21,310; 16.14% | Four or more sustained interruptions in the year |

Location: Exhibit 1 pp.1,3; values checked visually against physical PDF p.8.

## Methods and limits

- No public customer identities, raw meter histories, exact 72-hour count or 168-hour count.
- Instructions use IEEE 1366-2022 for single-interruption CELID and MED definitions; report narrative p.2 still refers to IEEE 1366-2012 for the system-average series.
- No separate transmission-cause tail table. External loss of supply is excluded from IEEE calculations.
- Whole-number entries conflict with the template's request for percentages; preserve this limitation.
