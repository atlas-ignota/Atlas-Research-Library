---
type: "source"
kind: "report"
title: "Review into the Optus outage of 8 November 2023 – Final Report"
author: ["Bean, Richard"]
issued: "2024-03"
publisher: "Australian Government Department of Infrastructure, Transport, Regional Development, Communications and the Arts"
link: "https://www.infrastructure.gov.au/sites/default/files/documents/review_into_the_optus_outage_of_8_november.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Service restoration and backup readiness after infrastructure failures"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Review into the Optus outage of 8 November 2023 – Final Report

## Provenance

Imported from `dot escher 2026-10-15/Optus Outage Review - Emergency Call Visibility and Independent Control.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. Issued follows the report cover, March 2024, rather than the draft's later April 30 release-date attribution.

## Who is behind it

Richard Bean leads the government-commissioned review, drawing on industry, emergency-service and regulatory expertise. Participants have operational knowledge and institutional interests.

## Facts

- Optus's separate management network "could not operate independently" of the failed network, preventing forced shutdown of still-radiating 3G stations that could obstruct alternative-network emergency calling (p.40). As of 2024-03; original source statement. ^c2imp20261015-52-f1

- At the emergency-call operator, "calls not camping on were not visible"; successful arrivals concealed upstream failures. "No partner bridge was established" despite an available coordination mechanism (pp.17,20–21). As of 2024-03; original source statement. ^c2imp20261015-52-f2

## Views

The review recommends an end-to-end custodian and cross-carrier/device testing (pp.21–24). Strong institutional diagnosis; proposed benefits are not measured intervention effects or proof of implementation. ^c2imp20261015-52-v1

## Summary

The Optus review identifies dependence within the management path that limited operators' ability to force changes during the outage. A management network can be separate yet still unable to operate independently. It also shows an observation problem: successful emergency-call arrivals did not reveal calls that failed earlier. Recovery design therefore needs both an independently usable control path and monitoring that can see failures outside the successful-service denominator.

## Key numbers

- Optus's separate management network "could not operate independently" of the failed network, preventing forced shutdown of still-radiating 3G stations that could obstruct alternative-network emergency calling (p.40). As of 2024-03; original source statement.

- At the emergency-call operator, "calls not camping on were not visible"; successful arrivals concealed upstream failures. "No partner bridge was established" despite an available coordination mechanism (pp.17,20–21). As of 2024-03; original source statement.

## Methods and limits

Thirty submissions and meetings with over a dozen organizations, not representative outage sampling (p.6). Technical causation, remediation and legal compliance were excluded (p.42); technical accounts depend on Optus/industry information (pp.12,19). No complete attempted-call denominator is established. Future remediation dates are targets, not retests (p.13).

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. Issued follows the report cover, March 2024, rather than the draft's later April 30 release-date attribution.

## Versions and access

- https://www.infrastructure.gov.au/sites/default/files/documents/review_into_the_optus_outage_of_8_november.pdf

## Reading — 2026-10-17 — codex-2 — gpt-6

**Provenance.** Read official PDF pp.13,20–21,40, following the existing note. Government-commissioned review; technical accounts depend on operators. Topics retained.

### Facts

- Optus's management network "could not operate independently"; remote access and manual shutdown of still-radiating 3G stations were unavailable (p.40). November 8, 2023; original review reporting operator dependencies. ^c2-20261017-dep-bean-f1
- Optus could not clarify emergency-call failure because the outage compromised communication with its own network. Its public warning came at "12.55pm" after some service restoration had begun (p.20). Same incident; original chronology, not the time engineers first knew. ^c2-20261017-dep-bean-f2
- The ECP saw arriving calls; failures upstream were invisible. A shared stakeholder teleconference was available, but Optus and the ECP did not initiate it (pp.20–21): "this did not occur". Same incident; original review. ^c2-20261017-dep-bean-f3

### Views and limits

The review judges shared oversight/communication would have improved response (p.21). No hours of incremental delay or complete observation-restoration time. The March 28, 2024 improvement target on p.13 is prospective, not a verified completed fix. ^c2-20261017-dep-bean-v1

## 2026-10-18 — codex-2 — gpt-6: technical-source boundary and rights

**Provenance.** Read official PDF pp.2,7,12. Technical causes are outside the review's remit (p.7); the p.12 context is explicitly "supplied by Optus". Topics retained.

### Facts
- The operator-supplied account says routers "automatically self-isolated" after routing changes exceeded defaults (p.12). November 8, 2023; repeats Optus, not an independent engineering finding. ^c2-20261018-telecom-f1

**Full-text disposition.** Unavailable: p.2 states "All other rights are reserved"; no reuse licence is printed there. Pages carry "OFFICIAL". No full text made. ^c2-20261018-telecom-rights

