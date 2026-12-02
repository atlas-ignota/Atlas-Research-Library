---
type: "source"
kind: "report"
title: "ASIC’s expectations for industry in responding to a market outage"
author: ["Australian Securities and Investments Commission"]
issued: "2021-11-24"
publisher: "Australian Securities and Investments Commission"
link: "https://download.asic.gov.au/media/scvil04f/rep708-published-24-november-2021.pdf"
report-number: "REP 708"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Financial trading controls, override and independent verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ASIC’s expectations for industry in responding to a market outage

**Provenance.** Original ASIC whole-market review of ASX incidents during the week of 16 November 2020. Read incident, cancellation, disabling and continuity findings; visually checked p.28 timeline row alignment against the PDF. Executive-summary p.4 has a 2021 typo; body/timeline establish 2020.

**Who is behind it.** Australian market regulator using market observations and stakeholder accounts. This report is separate from the IBM review of ASX’s upgrade and from the agency’s enforcement investigation; expectations are not themselves findings of a later penalty.

## Facts

- On 16 November 2020, erroneous bait-order creation was at 10:01; participant reports began 10:05; ASX paused at "10.24 am" (p.28, first three timeline rows; visually verified). Original chronology. Calculated intervals are 23 minutes from error and 19 minutes from reports to venue pause; neither is kill-command propagation time. ^f1
- The Enquire state normally prevented cancellations, but "five participants" used preconfigured cancel-on-disconnect (p.8). Original observation on 16 November 2020; no participant used that facility in the 2016 outage. ^f2
- From around midday 17 November, mass-cancel requests suffered "partial or complete failure" for participants and ASX Operations; staff then "manually cancel orders individually on a best-efforts basis" (p.11). Original incident finding; no per-request cancellation latency supplied. ^f3
- ASX "could not disable the dual posting functionality" of Centre Point Sweep orders (p.18). Monitoring/cancellation substituted, but one trade on 23 November matched before cancellation. Original failure account, November 2020. ^f4

## Views

- ASIC calls for realistic outage tests, mapped dependencies and validated fallback arrangements (pp.19–24). It warns cancel-on-disconnect can itself be ineffective when market components are impaired (p.24); no quantified fallback reliability estimate is given. ^v1

## Summary

The report distinguishes halting matching from cancelling standing orders. The initial venue pause left participants unable to cancel through the usual session state; five used cancel-on-disconnect. A separate next-day degradation affected mass cancellation for both participants and exchange staff, forcing individual manual processing. Some risky functionality could not be disabled, and monitoring was too late to prevent one later match. ASIC’s recommendations address dependencies and realistic testing, while its chronology documents decisions and failures rather than measured command latency.

## Key numbers

10:01 error, 10:05 reports, 10:24 halt (p.28); five cancel-on-disconnect users (p.8).

## Methods and limits

One outage sequence; no sampled-firm denominator, command benchmark or subsequent enforcement outcome. Table timing verified visually; other retained findings are narrative.
