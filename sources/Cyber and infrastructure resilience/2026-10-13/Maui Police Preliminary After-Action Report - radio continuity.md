---
type: source
kind: report
title: "Maui Wildfires of August 8, 2023: Maui Police Department Preliminary After-Action Report"
author: ["Maui Police Department"]
publisher: "Maui Police Department"
link: "https://www.mauipolice.com/uploads/1/3/1/2/131209824/aar_3-28-24.pdf"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Emergency communications during prolonged outages"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Maui Wildfires of August 8, 2023: Maui Police Department Preliminary After-Action Report

**Provenance.** Read Radio Communications and related dispatch discussion in the [FEMA Lessons Learned repository copy](https://lessonslearned-prod-media-bucket.s3.us-gov-west-1.amazonaws.com/s3fs-public/2024-09/Maui%20Wildfires%20August%202023%20Preliminary%20After%20Action%20Report.pdf). Preliminary 98-page edition; cover does not supply a publication date. Filename is not treated as proof of issue date. Full text wanted.

**Who is behind it.** Maui Police Department, under Chief John Pelletier, reviewing its own response. Operational primary account, with institutional interest and limited quantification of user-level delivery.

## Facts
- PSRS and HiWIN continued during a "complete failure of commercial electrical service for several days" (printed p.21, II.B). As of August 2023 fire; original department account. ^f1
- County-owned microwave/MPLS retained connection to "all but two sites"; those carrier-linked sites lost their connection to fire (p.21). As of incident; original infrastructure account. ^f2
- At the isolated sites, an "emergency system came online as designed" to retain critical police/fire talk groups (p.21). As of incident; original account, no details of the alternate path or fuel endurance. ^f3

## Views
- MPD credits earlier site and microwave investment for continuity (p.21); retrospective causal assessment, without a controlled counterfactual. ^v1

## Summary
This report offers concrete several-day radio-continuity evidence with a specified backhaul arrangement. It distinguishes sites on county-owned infrastructure from two sites reliant on a commercial carrier link, then identifies an emergency connection preserving essential talk groups.

Library inference: network ownership alone is not the decisive variable. The useful comparison is whether the backhaul and fallback survive the assumed event and serve the essential users. The observed county arrangement is evidence for that particular design, not a guarantee for every radio system with microwave.

Site isolation also matters. A radio system can keep local users talking while losing communication to the wider network; preserving one is not equivalent to preserving both. Cold-start exercises should include local traffic, remote coordination and loss of the connecting path.

Technical survival did not eliminate human constraints. The same reviewed section records misunderstandings, noise, call-sign confusion and heavy traffic. Consequently, an acceptance test should combine coverage and connectivity with usable messages under realistic conditions. Require accurate receipt and action, not simply an indicator that the network is operating.

The report does not explain how much fuel, battery replacement or operator rotation supported several-day continuity. Those records would determine whether this example can inform a multiweek design. Ask for the actual electrical and staffing history before treating the event as evidence of autonomous endurance, while retaining it as a strong example of functioning regional fallback.

## Key numbers
- Several days of commercial-power failure, p.21 (^f1).
- Two sites lost normal backhaul; emergency critical talk groups remained, p.21 (^f2–f3).

## Methods and limits
Department review of over 26 hours of recorded radio traffic (p.21) and response reconstruction. Infrastructure continuity is not perfect message comprehension; no quantified power/recharge timeline.
