---
type: "source"
kind: "report"
title: "Busbar Classification for Frequency: Credible Event Methodology and Trial Results"
author: ["Transpower New Zealand Limited"]
issued: "2019"
publisher: "Transpower New Zealand Limited"
link: "https://static.transpower.co.nz/public/bulk-upload/documents/Busbar%20Classification%20for%20Frequency%20v0.2.pdf?VersionId=3.fl3HjJQtLoGbGJwPqRvLWiaRv5FVqQ"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Busbar Classification for Frequency: Credible Event Methodology and Trial Results

## Provenance
Official Transpower methodology found through searches for documented island restoration estimates. Read the cover/version information, disclaimer and §2.9.2 fault-duration assumptions. Cover says October 2019; version history records earlier draft dates. No identifier shown.

## Who is behind it
New Zealand system operator developing an economic/technical methodology for busbar credible-event classification. It estimates consequences for risk classification. Its disclaimer says the report does not create a legal duty and represents Transpower’s opinion at publication.

## Facts

- For blackout-risk cases, Transpower estimates “the median time to restore island load to be 20 hours for the South Island and 30 hours for the North Island” (§2.9.2, p.9). Original model assumption, October 2019; these are not restoration standards, test results or observed blackout durations. ^f1
- The estimate is “based on the projected time to restore the core grid, with load restoration beginning as soon as generation is connected back to the system” (§2.9.2, p.9). Original modeling basis, 2019; a projected grid sequence rather than a measured service guarantee. ^f2
- For ordinary AUFLS-load reconnection in the trial classification, the source assumes “a conservative median time to restore AUFLS load of 2 hours” (§2.9.2, p.9). Original separate assumption; it must not be confused with the twenty/thirty-hour island-blackout values. ^f3

## Views

- Transpower describes the AUFLS assumption as conservative and bases island restoration estimates on projected core-grid work (§2.9.2). These are modeling judgments; no uncertainty distribution or independent validation of the twenty/thirty-hour medians is supplied in the inspected passage. ^v1

## Summary
The report assesses how frequency risks from busbar events should be classified. Its consequence calculations require assumed outage durations. For cases that can cause an island blackout, Transpower uses estimated median island-load restoration times of twenty hours in the South Island and thirty hours in the North Island. It explains that these estimates come from projected core-grid restoration, with load restoration beginning early as generation is reconnected.

These figures are unusually explicit official model inputs, which makes them useful for understanding planning assumptions. Their status is equally explicit: they are estimates used in a trial methodology. They are not mandatory deadlines, nationally achieved test results or durations from an actual total blackout. The report’s disclaimer also states that it creates no legal obligation.

The same section gives a two-hour median assumption for reconnecting load shed by automatic under-frequency arrangements. That is a different event and denominator. Combining it with island-blackout medians would obscure the restoration endpoint. The inspected text does not provide a confidence interval, detailed sensitivity analysis for these particular medians, or evidence of performance under damaged communications/control systems. The current Code’s qualitative restoration obligation should therefore remain the legal comparator, with this document separately labeled as modeled evidence.

## Key numbers
Estimated median island-load recovery: South Island twenty hours, North Island thirty hours. AUFLS trial assumption: two hours (§2.9.2, p.9).

## Methods and limits
Sampled methodology reading; estimates used for outage-cost/risk classification. No uncertainty interval, observed national restoration or binding deadline demonstrated in the inspected section.
