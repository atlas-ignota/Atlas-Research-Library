---
type: "source"
kind: "webpage"
title: "FAA Statements on Newark Liberty International Airport"
author: ["Federal Aviation Administration"]
issued: "2025-09-25"
publisher: "Federal Aviation Administration"
link: "https://www.faa.gov/newsroom/faa-statements-newark-liberty-international-airport"
accessed: "2026-10-19"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Air traffic service outages and contingency readiness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# FAA Statements on Newark Liberty International Airport

**Provenance.** Official rolling incident/status statements, dated 28 April–25 September 2025, found through targeted FAA searches and read across that sequence. Issued is the latest dated statement in the retrieved compilation, not the initial outage date. Separate FAA and Federal Register sources below verify physical upgrades and the later continuation of flight limits.

**Who is behind it.** FAA is the operator, regulator and public communicator. These are primary operational notices but do not publish a complete engineering investigation or independent safety review. Later material has promotional framing about agency responses; retain exact endpoints rather than infer full recovery from normal-operations language.

## Facts

- Newark's radar processing and controller location were separated: "The FAA system – called STARS - that processes radar data for Newark is based in New York" (7 May, Background). Telecommunications links fed Philadelphia TRACON, where controllers handled Newark arrivals and departures. As of 7 May 2025; original FAA architecture description. ^f1
- On **28 April 2025**, FAA slowed arrivals/departures after telecommunications and equipment issues: "Both have been resolved but now there are staffing issues at Philadelphia TRACON" (28 April statement). As of that day; original operational notice, with no exact onset or restoration time and no duration. The approximately 90-second duration is documented separately by the July OIG initiation memorandum. ^f2
- On **9 May 2025**, both communication and radar-display service were affected at Philadelphia Area C: "The outage occurred around 3:55 a.m. on Friday, May 9, and lasted approximately 90 seconds" (9 May statement). As of incident day; original FAA account. The passage gives no explicit timezone, so this note retains the source's clock label without adding one. ^f3
- On **11 May**, a further telecommunications issue prompted temporary flow reduction: "The FAA briefly slowed aircraft in and out of the airport while we ensured redundancies were working as designed" (11 May). It then says operations returned to normal. As of that day; original FAA account; no quantified interruption or ground-stop duration is provided here. ^f4
- On **19 May**, the radio-only interruption lasted about **two seconds at 11:35 a.m. local time**: "lost radio frequencies for approximately two seconds" (19 May). FAA reports aircraft remained safely separated and operations normal; it was investigating. As of that day; original operational statement, not a final cause finding. ^f5
- Staffing effects outlasted equipment restoration: some controllers "have taken time off to recover from the stress of multiple recent outages" (5 May). As of 5 May 2025; original FAA report, no personnel count or leave duration. ^f6
- The interim flight-rate limits took effect **20 May**: **28 arrivals and 28 departures per hour** during runway construction, otherwise **34 of each** through 25 October (20 May statement). "The new limits take effect on May 20." As of 20 May 2025; original FAA implementation announcement. Construction, staffing and equipment are jointly cited; the cap cannot be attributed solely to a 90-second signal loss. ^f7
- Runway construction completion did not immediately restore arrival use: "This runway will only be open for departures" while navigation aids were tested/calibrated (2 June). The agency expected a maximum arrival rate of 28/hour until checks finished, then 34/hour. As of 2 June 2025; original FAA status/plan, not a confirmed June 9 full-reopening date. ^f8
- Limits continued after technical repairs: the 25 September statement says the order extended limited rates through **24 October 2026**, increasing the limit from **68 to 72 total operations/hour**. "The FAA order also increases the hourly flight limit from 68 to 72 operations." As of 25 September 2025; original FAA notice. A later June 2026 legal extension supersedes the end date; see the linked order note. ^f9

## Views

- FAA says traffic-management restrictions preserve safety when staffing or equipment is inadequate (7 May, 13 May). Its proposed reliability measures include additional bandwidth, fiber, temporary redundancy and a local STARS hub. The May statements establish plans, while the July completion release establishes the fiber transition. ^v1

## Summary

The archive shows recurring failures of the communications path between New York's radar-processing system and Philadelphia controllers serving Newark. The 28 April notice already distinguishes resolved technical issues from continuing staffing constraints. The 9 May outage affected radar display and communications for about 90 seconds. Further problems on 11 May and 19 May have different reported effects; the May 19 statement describes only a two-second loss of radio frequencies, so it should not be counted as another identical radar blackout.

The operational fallback visible in these public statements is traffic reduction and functioning redundancy, with crew/controller resources, airport construction and equipment availability jointly limiting throughput. Full facility contingency procedures and the volume that could safely operate during loss of radar and radio are not published here. FAA also reports controllers taking stress-related time off, without a count or individual duration.

Flight limits persisted through a sequence of dated orders. Runway completion, validation of navigation aids, network transition and unrestricted scheduling are distinct outcomes. The archive's September endpoint is itself superseded by the June 2026 order extending limitations into 2027. This source provides no incident-attributable cancellation total or one timestamp when all normal capacity returned.

## Key numbers

- 9 May: around 03:55, approximately 90 seconds; timezone unstated in this passage.
- 19 May: around 11:35 a.m. local, approximately two seconds of radio-frequency loss.
- 20 May limits: 28 arrivals and 28 departures per hour during construction; otherwise 34 each.
- September revision: 72 total scheduled operations/hour, not 72 arrivals plus 72 departures.

## Methods and limits

Operator press chronology, not a final postmortem or complete system log. No precise April 28 onset/restoration clock, fallback throughput, individually attributable flight disruptions, or accepted local STARS commissioning date was obtained. Later FAA restrictions reflect staffing and construction as well as technical failures.

## Related sources

- [[Newark TRACON relocation - DOT OIG audit announcement July 2025]].
- [[Newark communications network - FAA fiber transition July 2025]].
- [[Newark operating limitations - FAA orders and June 2026 extension]].
