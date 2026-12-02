---
type: source
kind: report
title: "Order Issuing Findings and Closing Investigation — Lumen 911 outages of August 2023, April 2024 and July 2024"
author: ["Nebraska Public Service Commission"]
issued: 2025-01-14
publisher: "Nebraska Public Service Commission"
link: "https://www.nebraska.gov/psc/orders/state911/2025-01-14%20911-075%20PI-248%20911-077%20C-5581%20PI-252%20Order%20Issuing%20Findings%20and%20Closing%20Investigation.pdf"
report-number: "911-075/PI-248; 911-077/C-5581/PI-252"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["911 outages, provider reliability duties and enforcement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Order Issuing Findings and Closing Investigation — Lumen 911 outages of August 2023, April 2024 and July 2024

**Provenance.** Original Nebraska PSC final investigation order. Found through a read-only parallel search for later Lumen/FCC follow-through; independently read the opening and final findings, printed pp.1,37–41. This is a state investigation and contract-performance record, not an FCC enforcement order.

**Who is behind it.** Nebraska's public-service regulator, relying on exhibits, Lumen testimony, a 911 Authority LLC report and expert Brian Rosen. The Commission expressly credits Rosen and the consultant report (pp.38–39). The state is also a purchaser of the investigated 911 service, so contractual service expectations shape the findings. Underlying hearing transcripts and exhibits were not independently read.

## Facts

- The opening dates the August outage from approximately "7:00 p.m. on Thursday, August 31, 2023" to "7:20 a.m. on Friday, September 1, 2023" (p.1). The final findings describe inability to reach 911 "for over 10 hours" after separate Minnesota and Omaha fiber cuts (p.38). Original regulator record; these are differently stated endpoints within the same source, without a reconciled exact national outage duration. ^f1
- The Commission finds the August event's "lack of diversity and redundancy was the root cause" (p.38): the second fiber cut broke signaling between the aggregation switch and legacy network gateway. Original January 2025 finding for the August 2023 event. ^f2
- On April 17, 2024, "a single fiber cut in Kansas City, Missouri" disrupted Nebraska 911 for "a minimum of two hours", also affecting South Dakota and Nevada (p.38). Original final finding; these are Nebraska duration and multistate exposure, not a national failed-call total. ^f3
- That event exposed a repair intended to be temporary "about a decade ago" but never fully restored (p.38); the secondary route was unavailable, and Lumen had not completed "a full physical fiber audit in at least 11 years" (p.39). Original findings accepting the consultant report and Lumen testimony. ^f4
- July 9, 2024 affected 911 traffic in Nebraska and South Dakota "for over three and a half hours" (p.39). Inadequate backup power/equipment in Houston cascaded into Nebraska's signaling path; "all four met in the same facility in Houston" (p.39). Original final finding: four links did not create four geographically independent failure domains. ^f5
- The Commission closed the investigation and made the order effective January 14, 2025 (p.41): "this investigation shall be closed". It supports using available contract enforcement and potentially future complaints (pp.40–41), but this order does not impose a specified fine. Original procedural outcome. ^f6

## Views

- Nebraska PSC finds Lumen failed to provide contractually promised reliability/redundancy and recommends evaluating geographically diverse connections, eliminating aggregation points or SS7, and locating a gateway or data center in Nebraska (p.40). These are the Commission's options, not all completed changes. ^v1
- PSC recommends significant penalty provisions in any future agreement and a new procurement if Lumen cannot or will not provide a robust system (p.41). It prioritizes service improvement over depositing fines into the State School fund; no quantified causal penalty-effect estimate is offered. ^v2

## Summary

The final order joins investigations of three Lumen-related emergency-call outages. Its most valuable distinction is between apparent redundancy and actual independence. The August 2023 event involved two fiber cuts. The April 2024 failure required only one cut because a nominally secondary route still relied on an old temporary repair and lacked its intended diversity. The July 2024 failure involved four signaling links that all passed through one Houston facility with inadequate backup power and equipment during a natural disaster.

The source also preserves different time statements. Its opening gives an approximately 12-hour-20-minute August event window, while its final findings use “over 10 hours” for callers' loss of reachability. April's final finding is at least two hours in Nebraska; July's is over three and a half hours in Nebraska and South Dakota. It does not supply a reconciled national missed-call count, and its statement of aggregate Nebraska downtime is not a denominator for all callers or all states.

The Commission finds contract performance inadequate, credits expert and consultant evidence and closes the investigative dockets. It recommends architectural changes and fuller use of contractual remedies, with possible future complaints if cooperation fails. This procedural closure should not be mistaken for a paid penalty or completed network replacement. The case complements the FCC records by exposing specific route-auditing, aggregation and facility-power failures in more recent multistate incidents.

## Key numbers

- August opening: about 7 p.m. August 31 to 7:20 a.m. September 1, 2023 (p.1); findings: over 10 hours (p.38).
- April: minimum two hours in Nebraska (p.38); no full physical fiber audit for at least eleven years (p.39).
- July: over 3.5 hours; four links shared one Houston facility (p.39).

## Methods and limits

Read final findings and selected preceding testimony, not all 41 pages or the complete evidentiary exhibits. Strong state-regulator findings but partly dependent on a retained expert and consultant. No independently read end-to-end call log, verified mitigation retest or national injury census. No FCC final penalty for the April 2024 outage was located; the FCC's [April 18 investigation announcement](https://docs.fcc.gov/public/attachments/DOC-401928A1.pdf) is a separate preliminary action.
