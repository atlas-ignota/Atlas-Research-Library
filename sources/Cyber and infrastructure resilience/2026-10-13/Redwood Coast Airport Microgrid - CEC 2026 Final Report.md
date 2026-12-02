---
type: source
kind: report
title: "Redwood Coast Airport Microgrid"
author: ["Zoellick, Jim","Carter, David","Lehman, Peter"]
issued: 2026
publisher: "California Energy Commission"
link: "https://www.energy.ca.gov/publications/2026/redwood-coast-airport-microgrid"
report-number: "CEC-500-2026-006; EPC-17-055"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
full-text-checked: 2026-10-13
---

# Redwood Coast Airport Microgrid

**Provenance.** Initial reading covered the portal abstract and PDF cover/abstract/contents. The full-text pass downloaded the [January 2026 PDF](https://www.energy.ca.gov/sites/default/files/2026-01/CEC-500-2026-006.pdf) and read the operational-data limits on printed p.55 and islanding results on pp.59–62. Its suggested citation says 2025, unlike the 2026 cover and publication page.

**Who is behind it.** Schatz Energy Research Center, Cal Poly Humboldt project implementers; CEC EPIC grant. Self-reported project performance.

## Facts

- Reported over 38 months, as of 2026 publication: "63 islanding events" covering "71.8 hours of grid outage" (abstract p.iii; portal). Original project aggregate. The body identifies these as successfully served events and also records failed islands and brief voltage disturbances; see f3–f5. ^f1
- Design serves "19 retail customers" at approximately 330 kW peak, with 2.2 MW DC solar, 2.3 MW AC/8.87 MWh battery and 300 kW AC additional solar (abstract; portal). Original project account, 2026. ^f2

- The event denominator is 74: "Of the 74 islanding events, 63 were successfully served by the RCAM grid forming generator." There were 11 unsuccessful events, covered by existing airport and Coast Guard diesel backup (printed p.59). As of July 2022–August 2025; original project field record. ^f3

- Service hours and fallback hours differ: "There were 71.8 hours of successful islanded operation (90 percent) and only 8.2 hours during which backup diesel generators were needed." (printed p.60). As of August 2025; original field record. The 90% is an hours measure rather than an event success rate. ^f4

- Event counts include brief disturbances: "a portion of the recorded islanding events would not have resulted in actual power outages" (printed p.60). For March–August 2025, voltage sags/flickers accounted for over 60% of events and 24% of islanded hours (same passage). As of August 2025; original operational classification. ^f5

- Coverage is incomplete: "The data record for the period from April 2022 through August 2025 is noted to be 89 percent complete" (printed p.55). Sixteen months have partial data, and the first island-operation month is excluded as a shakedown period. As of August 2025; original data-collection limits. ^f6

- One failure cause remains at this site: "the grounding transformer issue will not be resolved at RCAM, requiring acceptance of rare, unsuccessful islanding events." (printed p.60). The reported 11 failures comprised three grounding cases, seven control-timing cases and one PG&E-system issue; timing problems were addressed in software (pp.59–60). As of the January 2026 report; original project account. ^f7

## Views

- Authors identify costs exceeding monetizable benefits and complex multi-customer operations as replication barriers (abstract; portal). No quantified confidence. ^v1

## Summary

The report documents a utility-circuit microgrid serving airport, Coast Guard and other customers, with operational data through August 2025. It provides field evidence beyond laboratory prototypes, but the successful aggregate in the abstract needs the denominator and failure account in the body. Of 74 recorded islanding events, 63 were served by the microgrid; 11 required existing backup diesel generators at the critical facilities. The 71.8 successful hours and 8.2 diesel hours describe separate layers of resilience. A reader should not treat 90% of hours served as the event success rate.

The controls sometimes island proactively on brief voltage sags or flickers, including events that would not have caused a sustained outage. Those brief disturbances dominated event counts in the final six months while contributing a smaller share of total hours. The data record is 89% complete, and the initial islanding shakedown month is excluded. These conditions limit comparisons with sites that use different event definitions, commissioning periods or data coverage.

Failures also provide useful engineering evidence. The report attributes them to grounding, control timing and a utility-system issue. Software changes addressed timing, but the grounding-transformer issue remains at this site; future similar designs are intended to include a transformer. This demonstrates both delivered service and integration limits. It does not establish resistance to hostile control or continuous multiday cyberattack endurance. The authors' concerns about costs and complex ownership remain relevant to replication, separately from the measured islanding outcome.

## Key numbers

- 74 events: 63 successful, 11 unsuccessful (p.59; f3).
- 71.8 successful hours, 8.2 diesel-backup hours, 90% of hours served (p.60; f4).
- March–August 2025 brief disturbances: over 60% of events, 24% of hours (p.60; f5).
- 89% data completeness; 16 partially recorded months; first island-operation month excluded (p.55; f6).
- Failure causes: three grounding, seven timing, one utility-system issue (pp.59–60; f7).
- Design ratings in f2 distinguish power and stored energy; aggregate hours are not single-event endurance.

## Methods and limits

Self-reported metered field performance, with missing data and commissioning exclusions stated on p.55. Table 7 counts successful and unsuccessful events, while its delivered-load fields and Table 8 generation fields concern successful events. Proactive transient-triggered islands and diesel fallback need separate accounting. No hostile-controller or multiday endurance test is established. The public report notes omitted confidential material and redacted tests; its publication does not expose every technical appendix. Specific earthquake endpoint: [[Redwood Coast Airport Microgrid - RCEA Operator Account]].
