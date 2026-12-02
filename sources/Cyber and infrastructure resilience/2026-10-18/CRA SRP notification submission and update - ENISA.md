---
type: "source"
kind: "webpage"
title: "CRA SRP Guidance - AR Notification submission and update"
author: ["European Union Agency for Cybersecurity (ENISA)"]
issued: "2026-09-12"
publisher: "European Union Agency for Cybersecurity (ENISA)"
link: "https://www.enisa.europa.eu/topics/product-security/single-reporting-platform-srp/cra-srp-guidance-ar-notification-submission-and-update"
accessed: "2026-10-18"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cyber Resilience Act reporting implementation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
license: "ENISA website reproduction authorization with source acknowledgement; legal notice section 1.2"
status: "unreviewed"
standing: "noncanonical"
---

# CRA SRP Guidance - AR Notification submission and update

## Provenance
ENISA's step-by-step submission guidance, read in helper-fetched source text. The page itself says last updated 12 September 2026; the hub's different synopsis date is not substituted. Screenshots were not transcribed or used for numeric claims.

## Who is behind it
ENISA, platform operator. Primary documentation of interface workflow and notifications, with an explicit best-knowledge/change caveat; not a report of filings made by manufacturers.

## Facts
- An early warning can select an approved manufacturer or one "pending validation" (Submit an Early Warning). As of the 12 September page read 18 October; original workflow specification. ^f1
- Later stages build on an existing case: the 72-hour stage requires an early warning, and the final stage requires both earlier stages (preconditions): "An Early Warning has already been submitted." As of this page; original specification, not a resetting of the statutory awareness clock. ^f2
- Other concerned CSIRTs receive each stage only after "manual dissemination by the CSIRT Designated as Coordinator" (Expected results). As of this page; original operator workflow, distinct from the legal requirement to disseminate without delay. ^f3
- Submitted early warnings trigger alerts/email to the coordinating CSIRT, ENISA and associated representatives. Full ENISA access at later stages is qualified where PEC is invoked (Expected results): "only when Particularly Exception Circumstances have not been invoked". As of this page; original workflow description; exact legal conditions remain Article 16(2). ^f4
- A final report makes the case "non‑editable" to the reporting user, and a saved draft is "visible only to you" (Update preconditions/Expected results). As of this page; original interface specification. ^f5

## Views
- ENISA treats the three-stage case as a progressive workflow and warns that guidance can change. No evaluation of submission quality, response times or security outcomes is offered. ^v1

## Summary
The guide makes the reporting sequence concrete: create an early warning, complete required fields, select the manufacturer, and either submit or save a private draft. The 72-hour notification and final report then add information to that existing case. Required-field errors can block submission.

Its most consequential operational distinction is between submission and onward sharing. The coordinating CSIRT and ENISA are notified according to the documented rules, but other affected CSIRTs receive stages after the coordinator manually disseminates them. Thus a manufacturer's successful submission is not, by itself, evidence of the time another national team received it.

The page also explains that a saved draft is private and that final reports become noneditable. Those details matter for a PSIRT handing work between staff or correcting an evolving investigation. The current FAQ should be consulted alongside this older dated page, especially for representative counts and reminder behavior. No live submission, first filing or report-volume statistic is documented here.

## Key numbers
- Source's own update date: 12 September 2026.
- Three linked stages: early warning, 72-hour notification, final report (submission headings). These are stages of a case, not three independent incidents.

## Methods and limits
Read the complete textual instructions; illustrative screenshots are represented only as captions/placeholders in the companion. Page text is dated separately from the hub's October version announcement. No portal use, response-latency measurement or proof of actual dissemination.
