---
type: "source"
kind: "report"
title: "Domestic Disasters and Geo-Spatial Technology for the Defense Logistics Agency"
author: ["Nerg, Amanda","Stuckenschneider, Kristie"]
issued: "2014-12-22"
publisher: "Naval Postgraduate School, Acquisition Research Program"
link: "https://www.dair.nps.edu/bitstream/123456789/2161/1/NPS-LM-14-204.pdf"
report-number: "NPS-LM-14-204"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Emergency fuel supply and delivery during infrastructure outages"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Domestic Disasters and Geo-Spatial Technology for the Defense Logistics Agency

## Provenance
NPS sponsored research report found through a search for DLA fuel-delivery data. Read the abstract, sponsor/disclaimer and methods/results discussion on pp.23–28 and 43–45; skimmed route-output pages. The complete report is preserved, but no actual route-time table is treated as observed performance.

## Who is behind it
Military graduate researchers advised by Cameron MacKenzie and Douglas Brinkley; supported by NPS's Acquisition Research Program, with DLA supplying operational data. The report advocates integrated GIS and explicitly disclaims an official federal-policy position. No causal field trial of GIS was conducted.

## Facts
- DLA supplied data for "47 first responder locations" using one modeled depot at Fort Dix, New Jersey (p.23). Original analysis of Sandy response records; wider DLA operations are outside this dataset. ^f1
- Six locations received their stated requirement,28 excess and 13 less (p.24): "13 locations did not receive their demanded requirement". Original record comparison, 2012 Sandy. The authors simultaneously warn requirements and tracking were unreliable; this is not verified unmet critical-site demand. ^f2
- Page24 reports502,000 gallons required versus 893,840 delivered; p.43 instead says502,500 required. Short anchors: "502,000 gallons" (p.24), "502,500 gallons" (p.43). Original internal inconsistency retained; do not silently choose a total. Page43 also misdates its retrospective window to 2013; methods/results repeatedly specify2012. ^f3
- The optimization assumes "all roads are passable" (p.28) and sets each site's daily demand equal to recorded delivery (pp.26,28). Original model design, 2014 analysis of November 5–9, 2012 records; predicted routes are not historical journey or delivery waits. ^f4

## Views
- The authors recommend integrated GIS and better demand communication, reasoning that incomplete ordering records explain mismatched quantities (pp.43–45). They assume rather than measure resulting response improvements. ^v1

## Summary
This report combines a review of disaster coordination problems with a routing model built from DLA fuel-distribution data. Its operational evidence covers47 first-responder locations and shows a poor match between recorded requirements and deliveries: six exact matches,28 excesses and 13 shortfalls. The authors say the usual electronic tasking procedure was bypassed and reliable requirements were unavailable. Even the report's aggregate required-fuel total differs between its methods chapter and conclusion, limiting precise accounting claims.

For the optimization, the researchers therefore substitute actual delivered quantities for daily demand. They model a Fort Dix depot, truck capacity and routes for November 5–9, 2012. Roads are assumed passable, customer communication continuous and unloading time effectively fixed/excluded from the route calculation. Truck numbers are computed from demand and capacity rather than independently demonstrating fleet availability.

The routing exercise illustrates what better location and requirement data might enable; its hours and routes are not observed deliveries. In particular it cannot show how long hospitals or generators waited, whether a stockout occurred, or what route would remain usable in a broad infrastructure failure. The dataset nonetheless supplies a useful counterpoint to the agency's favorable response narrative: moving large volumes does not guarantee correctly targeted quantities or auditable completion.

## Key numbers
-47 locations;6 exact,28 excess and 13 deficient recorded matches (pp.23–24; f1–f2).
- Required total conflicts:502,000 on p.24;502,500 on p.43. Delivered893,840 appears in both passages (f3). No plotted/table row alignment used.

## Methods and limits
Historical operational records plus a prospective optimization; no experiment. Uncertain requirements, internally inconsistent totals and a mistaken year in the conclusion. Assumed roads, communications, unloading and computed vehicle availability preclude using modeled hours as a delivery guarantee.
