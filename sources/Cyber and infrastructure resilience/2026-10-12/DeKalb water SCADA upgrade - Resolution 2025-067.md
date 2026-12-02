---
type: source
kind: report
title: "Authorizing the Award of a Contract to Tri-R Systems Inc. to Upgrade the Supervisory Control and Data Acquisition (SCADA) System — Resolution 2025-067"
author: ["Netzer, Justin","City of DeKalb Public Works Department"]
issued: 2025-06-04
publisher: "City of DeKalb"
link: "https://www.cityofdekalb.com/DocumentCenter/View/19390/12-Res-2025-067"
report-number: "Resolution 2025-067"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Installed OT patchability and replacement cycles", "ICS vulnerability disclosure to deployed fix"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DeKalb water SCADA upgrade — Resolution 2025-067

**Provenance.** Original June 4, 2025 utility-superintendent memorandum and resolution/proposal bundle. Found through municipal SCADA replacement searches; read the five-page memorandum and resolution text. The bundle also contains contractor proposal pages that were not fully extracted. On 2026-10-12 the full-text pass checked f1–f4 and v1–v2 against the PDF (fetched directly from the link). The PDF has 29 pages: memo pp. 1–5, resolution p. 6, and pp. 7–29 image-only with no text layer, so the exhibit pages were not reproduced or checked. All Facts and Views quotes and pages match. One correction was made in Methods and limits: the resolution's title says change orders "up to $666,600", its third recital says $66,600 and its §2 says $66,000, so it is not "title and memorandum" that use $66,600. The resolution's passage clause names the June 9, 2025 regular meeting, but this agenda copy is unsigned, so adoption is not shown by it. Full text: DeKalb water SCADA upgrade - Resolution 2025-067 - Full text.

**Who is behind it.** Utility superintendent Justin Netzer requests a municipal procurement award. Operator testimony is firsthand but supports a spending proposal; equipment obsolescence was not independently tested. Contractor recommendations influence scope.

## Facts

- Staff say SCADA was last updated in 2014, runs on unsupported Windows 7 and uses PLC equipment "discontinued since 2018" (p.2, Aging Water Treatment Facilities). As of June 4, 2025; original operator account. Discontinuation does not by itself establish firmware patch unavailability. ^f1
- Communications failures require staff to "take over manual operations" (p.2). Same date; original account, without frequency or measured water-service loss. ^f2
- Proposed comprehensive upgrade takes "18–24 months" from its start (p.2, Downtime); each plant/well would be addressed individually. Same date; original project forecast, not an observed completion interval. ^f3
- Staff request "$606,000" for the full award, or $666,600 including contingency (pp.1,5). Funding would exhaust the designated capital fund and draw surplus watermain funds (p.2). Same date; original budget proposal. ^f4

## Views

- Staff describe water-system upgrades as typically occurring every "15-20 years" (p.2). This is a local practitioner's generalization, not a surveyed national cycle; it also differs from the listed 2014 SCADA update. ^v1
- Netzer recommends the full upgrade and a contingency, reasoning from support problems, integration and operational reliability (pp.2–5). No quantified confidence; claimed benefits have not been verified after delivery. ^v2

## Summary

This is a concrete operator record of legacy controls still working while their support environment deteriorates. The city describes an older operating system, out-of-date application software, a server over nine years old and discontinued PLC equipment. Staff also describe operational consequences: communication failures sometimes force manual work at night or on weekends. The memorandum does not establish a cybersecurity compromise or water outage.

Its most useful timing measure is the proposed eighteen-to-twenty-four-month delivery period. Renewal includes equipment, programming, configuration, testing, training and commissioning across treatment plants and remote wells. That scope explains why buying replacement hardware is only part of the work. It remains a forecast from a procurement document; no completion record was inspected.

The budget is similarly specific to this scope. The full proposal includes optional local screens and spare parts as well as the base controls upgrade. Funding requires the designated capital allocation and surplus from a separate watermain project. These are stronger leads on actual adoption constraints than a generic claim that all utilities lack funds.

Staff's fifteen-to-twenty-year statement is useful contextual opinion, but should not be transferred to each electronic component. The same document distinguishes facilities around twenty years old from a SCADA update eleven years earlier. None of these numbers gives the share of national OT that cannot be patched or replaced promptly.

## Key numbers

- SCADA update 2014; PLC discontinuation reported since 2018 (p.2; f1).
- Expected delivery 18–24 months after start (p.2; f3).
- Base $560,000 + $25,000 screens + $21,000 spares = $606,000; staff contingency ceiling $666,600 (pp.1,3–5; f4).
- Staff's general water-system upgrade interval 15–20 years (p.2; v1).

## Methods and limits

Procurement memorandum, two proposals and resolution text; one utility, no representative denominator. No verified start/completion date. The resolution's §2 prints $66,000 for change orders, while its third recital and the memorandum's contingency use $66,600 and its title speaks of change orders "up to $666,600" (the total ceiling); retain the staff-request basis, not a reconciled legal ceiling. Operating-system support and discontinued parts are different constraints.
