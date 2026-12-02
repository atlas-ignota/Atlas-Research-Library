---
type: source
kind: report
title: "Report on the FERC-NERC-Regional Entity Joint Review of Restoration and Recovery Plans — Recommended Study: Blackstart Resources Availability (BRAv)"
author: ["Federal Energy Regulatory Commission staff","North American Electric Reliability Corporation staff","Regional Entity staff"]
issued: 2018-05-02
publisher: "Federal Energy Regulatory Commission"
link: "https://www.ferc.gov/sites/default/files/2020-05/bsr-report.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets", "Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Report on the FERC-NERC-Regional Entity Joint Review of Restoration and Recovery Plans — Recommended Study: Blackstart Resources Availability (BRAv)

**Provenance.** Original May 2018 study; FERC release verifies 2018-05-02. Read Executive Summary/methods, proposal-ranking pp.20–22, recommendations on simulations/testing and Appendix 4 pp.52–53. The 2023 report cites it under the broader Joint Review title; FERC's web catalogue calls it the staff report on sufficient blackstart capability. Same work, not separate evidence. Full text: Blackstart Resources Availability - FERC NERC 2018 - Full text.

**Who is behind it.** Joint staff and nine volunteer entities. Staff recommendations do not necessarily express Commission views; selected cooperative sample.

## Facts

- One participant ranks blackstart candidates partly by the "number of independent cranking paths to multiple target generating facilities" (p.21). Original observed practice, May 2018; not a universal industry method. ^f1
- In Appendix 4, testing stopped because next-start owners "could not consent to energizing their unit loads" (p.53). Original example, same date; a successful path-energization test was incomplete. ^f2
- The sample was "nine volunteer registered entities" (Executive Summary, p.2). Original methods, May 2018; selected rather than random national sample. ^f3

## Views

- Joint staff recommend validating models and expanding tests to cranking paths and next-start energization where feasible (Executive Summary/IV.D–E). Technical judgment, no quantified cyber-restoration confidence. ^v1

## Summary

Selection criteria include startup speed, electrical and load proximity, capacity/reactive capability, fuel assurance, independent paths and the number of transformers along them (pp.20–22). This supports choosing restoration-critical dependencies rather than merely choosing large facilities.

Library inference: start with the service outcome, map the feasible sequences that reach it, and find which components or support functions lack substitutes. A site may be important because it connects a restart sequence, even when its ordinary grid consequence score is low. Compare alternative paths under the same availability assumptions, then review whether common dependencies undermine apparent redundancy.

Testing also has a boundary problem. A demonstrated segment should be labelled as such, with untested next-start and load-pickup steps disclosed. The final assurance can combine safe field tests and validated simulations, but must identify the evidence supporting each segment.

## Key numbers

- Nine selected volunteers (Executive Summary).
- Appendix 4 test reached the path boundary but not next-start auxiliary loads (pp.52–53).

## Methods and limits

Plan review, simulations and selected expanded tests. No national asset total and no universal 72-hour result.
