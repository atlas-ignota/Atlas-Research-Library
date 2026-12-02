---
type: source
kind: report
title: "NATF CIP 014-2 Requirement R1 Guideline"
author: ["North American Transmission Forum"]
issued: 2017-03-02
publisher: "North American Transmission Forum"
link: "https://www.natf.net/docs/natfnetlibraries/documents/resources/planning-and-modeling/natf-cip-014-2-r1-guideline-open.pdf"
report-number: "Version 2017-1"
accessed: 2026-10-12
license: "Open Distribution; not for sale or commercial use; copyright 2017 NATF"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NATF CIP 014-2 Requirement R1 Guideline

**Provenance.** Six-page public industry implementation guide, read in full. Original edition 2015-1; this same-work revision changes references to CIP-014-2. Full text: NATF CIP 014-2 Requirement R1 Guideline - Full text (made from the Internet Archive's 2024-08-30 copy of the linked PDF, because the natf.net link returned HTTP 404 on 2026-10-12). On 2026-10-12 the full-text pass checked the three quotes and their page references against the PDF and found them correct.

**Who is behind it.** Transmission-owner forum explaining a compliance approach, endorsed by NERC on 2017-05-08. Expertise is operational; it is voluntary guidance and historical, rather than the revised CIP-014-4 text.

## Facts

- The five-step guidance generally evaluates "one station at a time, not a combination of stations" (Step One, p.3), with proximate-site grouping discussed. Original guidance, 2017-03-02. ^f1
- Allowed "operator action/planner discretion" is a modelling choice affecting whether a site is screened out (p.5). Original guidance, same date. ^f2
- NATF reports NERC endorsement "on 5/8/17" (cover). As of 2017-05-08; repeats the NERC endorsement event, whose separate approval record was not read. ^f3

## Views

- NATF recommends stressful operating cases, declared consequence criteria and appropriate electrical analysis (Steps Two–Five, pp.3–6). Engineering guidance without a quantified validation claim. ^v1

## Summary

The five-step method moves from applicability to case selection, initiating event, consequence criteria and analysis. It exposes how assumptions about mitigation affect asset classification. Physical layout and whole-site loss matter alongside electrical connectivity.

Library inference: this is a useful historical method but needs stricter assumptions for the pitch. If the scenario removes normal digital control, the assessment cannot quietly credit ordinary operator actions. Each credited recovery or mitigating action should have an available mechanism and a feasible execution time.

Single-site screening also leaves a gap for simultaneous losses across distant sites. A mandate should assess defined combinations relevant to restoration dependencies, rather than assuming the single-site union captures every consequential combination. The current standard and this older guide should be cited separately.

## Key numbers

- Five assessment steps (pp.3–6).
- NERC endorsement 2017-05-08 (cover).

## Methods and limits

Historical implementation example. Does not model outage duration or establish a count; superseding mandatory provisions must be checked in CIP-014-4.
