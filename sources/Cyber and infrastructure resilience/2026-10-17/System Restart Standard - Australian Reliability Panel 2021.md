---
type: "source"
kind: "standard"
title: "The System Restart Standard"
author: ["Australian Energy Market Commission Reliability Panel"]
issued: "2021-01-28"
publisher: "Australian Energy Market Commission"
link: "https://www.aemc.gov.au/sites/default/files/2021-08/SRS%20Review%20-%20System%20Restart%20Standard%20-%20FOR%20PUBLICATION_0_0.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Black-start service procurement and restoration plan requirements"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The System Restart Standard

## Provenance
Official Reliability Panel standard found through AEMO’s September 2026 annual restart-services report and the AEMC’s 2020 review page. Read all four PDF pages; rendered page 4 to check every Table 1 row and column. No DOI or arXiv identifier is shown.

## Who is behind it
The statutory Reliability Panel sets the procurement benchmark under National Electricity Rules clauses 8.8.1 and 8.8.3. This is an original standard, not an independent assessment of operator readiness. Its design incorporates technical and economic considerations, including sensitive loads.

## Facts

- Effective date: “This standard is effective from 28 January 2021.” (§1, PDF p.1). Original instrument; this is the version AEMO identifies as applicable to FY2025–26 procurement. ^f1
- The clock is a procurement target: “It is not a specification of any operational requirement that should be achieved in the event of a major supply disruption.” (§3, PDF p.2). As of 28 January 2021; original standard. It requires restored generation and transmission capability, not a guaranteed customer restoration result. ^f2
- Table 1 specifies “Level of Restoration”, “Restoration time” and “Required Aggregate Reliability” (PDF p.4; original, effective 28 January 2021). Visually verified targets are below; all amounts are MW of generation/transmission supply capability in the named electrical sub-network. ^f3

| Electrical sub-network | Restoration level (MW) | Within hours | Required aggregate reliability |
|---|---:|---:|---:|
| Queensland | 1,650 | 4 | 90% |
| New South Wales | 1,500 | 2.0 | 90% |
| Victoria | 1,100 | 3.0 | 90% |
| South Australia | 330 | 2.5 | 90% |
| Tasmania | 300 | 2.5 | 95% |

- Geographic supplements require “at least 500 MW of generation capacity north of Sydney within four hours” with at least 75% aggregate reliability, and “at least 825 MW of generation capacity north of Bundaberg within four hours” with at least 80% aggregate reliability (§5, PDF p.3). Both must restart independently without drawing power from the power system. Original 2021 requirements; these add to the Table 1 regional requirements. ^f4
- Table 1 footnote 5 says the timeframe “does not refer to the time required to restore supply to all customers”, which “could be significantly longer” (PDF p.4). The standard assumes no neighboring sub-network supply except procured SRAS (§2(2), p.1). Original scope assumptions, effective 2021. ^f5
- “Aggregate reliability is the probability” of restoring the specified generation and transmission level within the specified time (§4, PDF p.2). As of 2021; original definition, incorporating service availability, start performance and relevant network reliability. ^f6

## Views

- The Panel directs AEMO to consider electrical, geographical and energy-source diversity and single points of failure (§8, PDF pp.3–4). This is a prescriptive design judgment; the standard reports no empirical confidence interval or restoration trial. ^v1

## Summary
The 2021 Australian standard supplies explicit comparators for initial system restart capacity across the five NEM electrical sub-networks. The target quantities are fixed MW levels, ranging from 300 MW in Tasmania to 1,650 MW in Queensland, with time limits from two to four hours and aggregate reliability requirements from 90% to 95%. Additional northern New South Wales and Queensland locational requirements have separate four-hour clocks and lower required probabilities. All figures and locations are recorded in Facts rather than translated into a national load percentage.

The distinction between a procurement benchmark and an operational outcome is explicit. AEMO is to procure services sufficient to achieve these milestones after a major disruption; the instrument does not promise their achievement in a particular blackout. Its system endpoint is the generation and transmission capability needed to deliver supply. Reconnecting every customer can take much longer. Its no-neighbor-support assumption also differs from restoration histories that used live interconnectors.

Reliability is a probability of achieving the specified level within the specified time, not a percentage of demand restored. The standard asks AEMO to combine individual service reliability with diversity and common-failure considerations. It contains no achieved test result, modeled restoration distribution or actual blackout timeline.

## Key numbers
Table 1, PDF p.4: 1,650/1,500/1,100/330/300 MW within 4/2/3/2.5/2.5 hours, respectively; §5, p.3: north-of-Sydney 500 MW and north-of-Bundaberg 825 MW within four hours.

## Methods and limits
Normative procurement standard; no outcome evaluation. PDF extraction shifts rows in Table 1 even with layout mode, so the table above was checked against a rendered original page. It applies to NEM sub-networks, not every Australian electricity system. Read with the current-year AEMO procurement/testing report and the future-effective revision below.

## Other versions
The Panel adopted a replacement on 11 December 2025, effective 1 July 2027: [new standard](https://www.aemc.gov.au/media/104775). The local fetch was blocked by HTTP 403. Its revised targets are recorded from the final determination in [[System restart review - Reliability Panel final determination 2025]]; do not apply the 2021 table to post-July-2027 procurement without checking that revision.
