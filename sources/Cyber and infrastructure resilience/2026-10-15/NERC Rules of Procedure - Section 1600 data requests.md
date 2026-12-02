---
type: source
kind: standard
title: "Rules of Procedure of the North American Electric Reliability Corporation"
author: ["North American Electric Reliability Corporation"]
issued: 2023-11-28
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/who-we-are/rules-of-procedure/nerc-rop.pdf"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric reliability governance and regulatory oversight"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NERC Rules of Procedure — Section 1600 data requests

## Provenance

Read Section 1600, printed pp.96–99, of the without-appendices edition linked by NERC's current Rules of Procedure page. Cover/footer gives effective November 28, 2023; this is the retrieved edition, not a claim that all appendices remain at that date. HTML's embedded links were needed because browser extraction showed only the footer. No DOI/arXiv ID.

## Who is behind it

NERC's governance and data-access rules, grounded in FPA §215 and 18 CFR §39.2(d). They describe authority and process rather than any specific collection's completeness.

## Facts

- Section 1601 separates these requests from standard-specific data obligations and compliance/enforcement data production: "the Requirements in the Reliability Standards govern" (p.96). Original rule, retrieved 2026-10-15. ^f1
- A proposed request must specify uses, validation, reporting population, schedule, dissemination restrictions and burden; restrictions may include "aggregating" or "identity masking" (§1602.2.1, pp.96–97). Original rule, same date. ^f2
- Registered entities "shall comply with authorized requests"; NERC may seek FERC enforcement for U.S. nonresponse (§1603, p.97). Original rule, same date. ^f3
- Confidentiality invokes Section 1500 and can include additional protections (§1605, p.98): "held confidential". Original rule, same date. ^f4

## Views

- Library inference: an authorized Section 1600 request can supply mandatory implementation data without making the raw security inventory public. Public aggregate publication still needs an explicit specification. ^v1

## Summary

Section 1600 is a collection mechanism, not an assurance that NERC asks every implementation question. Different requests can collect storm measurements, operating events, inventories or capability declarations. Their requested fields determine what later aggregates can establish.

The procedure already calls for a reporting universe, validation method and dissemination restrictions. A cyber-survivability proposal should fill those design choices explicitly, with protected asset-level returns and scheduled anonymized coverage/results. Standard compliance evidence and Section 1600 analytical data remain distinct channels; the 2026 cold-weather report illustrates reconciliation problems when the two use different units of observation.

## Key numbers

- Ordinary procedure: OER advance notice at least 21 days; public comment 45 days; Board authorization and possible appeal, §1602. Expedited rules differ (§1606). These are procedural periods, not installation deadlines.

## Methods and limits

Only Section 1600 was substantively read. The current landing page's main ROP link retrieved this edition; proposed 2026 modernization materials were not treated as operative amendments. No inference that every request produces public results or has perfect response compliance.
