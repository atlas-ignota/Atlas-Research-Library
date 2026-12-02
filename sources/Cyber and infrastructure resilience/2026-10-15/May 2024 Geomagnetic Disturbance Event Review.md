---
type: "source"
kind: "report"
title: "May 2024 Geomagnetic Disturbance Event Review"
author: ["North American Electric Reliability Corporation"]
issued: "2026-01"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/programs/rapa/gmd/reference-documents/may-2024-gmd-event-review.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Geomagnetic storm risk and grid protection"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# May 2024 Geomagnetic Disturbance Event Review

## Provenance

NERC staff review found via its reliability-report/GMD data collection pages; full report read by delegated reader, parent checked operating-action/data sections and conclusions. Publication is January 2026, event May 2024. This reviews observed operations rather than auditing TPL-007 implementation.

## Who is behind it

NERC administers reliability standards and reports performance of the system it oversees. It combines operator interviews with its own GMD, transmission/generation availability and misoperation data. Reporting gaps and limits to equipment coverage are acknowledged. No independent causal counterfactual isolates the standard's effect.

## Facts

- RC/TOP operating procedures have been required since 2015, with the report citing EOP-010-1 (p.3). Exact attribution: "See Reliability Standard EOP-010-1" (n.3). As of 2026 review; original standards context, not attribution of all actions to TPL-007. ^f1
- Operators canceled maintenance, recalled outaged equipment, reconfigured networks, scheduled generation and put filters/blockers into service (pp.3–4): "Placing GIC blocking devices in service" (p.4). As of May 2024; original NERC synthesis of post-event operator accounts. Device counts, owners and CAP attribution are absent. ^f2
- The dataset contains measurements from "over 397 GIC monitors and 15 magnetometers" (p.5). As of May 2024 data collected for this review; original NERC count. Monitoring devices are neither blockers nor uniquely protected-transformer counts; Canadian entity measurements were absent (p.6 n.6). ^f3
- Highest U.S. reported measurement was "175.7 amps" in Wisconsin (p.6), expressly total DC in the neutral. As of May 11, 2024; original measurement summary. It must not be compared directly with effective amps-per-phase TPL thermal-study thresholds. ^f4
- NERC found no reported transformer GIC outages/degradations in TADS (pp.14–15); this system does not itself track SVC/capacitor-bank effects. It calls for examining sparse regional GADS reporting. Exact limit: "are not tracked in TADS" (p.15). As of review; original reporting-system finding, not proof of zero latent damage. ^f5

## Views

- NERC credits early warning and operating procedures with enabling protective actions; six-hour notice gave time for substantial preparation (pp.2–4). This is an institutional assessment from one event, not a controlled causal estimate. ^v1
- Its conclusion says the grid remained stable and all load served, but the storm was weaker than March 1989; TPL's benchmark is described as at least 2.5 times 1989 strength (p.18). Successful Gannon response therefore does not demonstrate benchmark survival. ^v2
- NERC recommends better monitoring quality, reporting of equipment impacts, model validation and assessment of harmonics/thermal response (pp.18–19). It does not declare the risk resolved. ^v3

## Summary

The report supplies observable protection in use: warnings reached operators, maintenance was changed, network and generation configurations were adjusted, and existing blockers were activated. This is stronger evidence of operational implementation than the existence of a plan. Some unit deratings, relays and support-equipment disturbances still occurred, though NERC reports the bulk system stayed stable.

It does not give an installation census or compliance-spending total. Its 397-plus figure is a measurement network; the action list's blockers could include pilot devices installed under other programs. The report explicitly connects the operating requirement to EOP-010, so treating every action as an effect of TPL-007 would misattribute the precedent. Monitoring coverage is incomplete and reporting of some types of equipment is absent or unexpectedly sparse. A stable result during a weaker storm also cannot establish performance at the modeled extreme or rule out slowly developing damage.

## Key numbers

- Six hours advance warning (pp.2–4); over 397 GIC monitors/15 magnetometers (p.5/f3).
- 175.7 A maximum total neutral DC measurement (p.6/f4), not A/phase.
- Five GADS generator-effect records, all NPCC, in Table 1 p.14; reporting incompleteness prevents treating this as an exhaustive event tally.

## Methods and limits

Operator interviews and administrative measurement/event systems, with different reporting populations. Not a national CAP audit, hardware inventory, expenditure survey or standard-effect evaluation. Underlying equipment reports/measurements were not independently reproduced in this run.
