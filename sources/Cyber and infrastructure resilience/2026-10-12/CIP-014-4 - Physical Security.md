---
type: source
kind: standard
title: "CIP-014-4 — Physical Security"
author: ["North American Electric Reliability Corporation"]
issued: 2026-06-17
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/standards/reliability-standards/cip/cip-014-4.pdf"
report-number: "CIP-014-4"
accessed: 2026-10-12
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

# CIP-014-4 — Physical Security

**Provenance.** NERC's published standard; requirements, Attachment 1 and version history read after locating FERC's September 2026 approval. The PDF still marks FERC approval TBD; the separate approval order resolves that stale field. Full text: CIP-014-4 - Physical Security - Full text.

**Who is behind it.** NERC develops industry reliability standards under regulatory oversight. This is a normative requirement, not a measured restoration result; no separate funding stated.

## Facts

- R3 requires documented consequence thresholds and both steady-state and dynamic analysis at peak/off-peak load: "unacceptable generation and load loss" (R3.1, p.2). Original standard, adopted 2026-06-17. ^f1
- The assessed initiating site assumes "Prior loss of communication and Protection Systems" (R3.3.1.1, p.2). Original, same date; this assumption is site-specific. ^f2
- R2's proximity distance is "within 1500 feet or 457 meters" (p.2); R6 requires unaffiliated verification. Original, same date. This is a distance, not an asset count. ^f3
- R1/R5 use "36 calendar months" for recurring identification/assessment (pp.2–3); R6.2 gives verification 90 calendar days (p.4). Original requirements, adopted 2026-06-17. ^f4
- Attachment 1 includes "500 kV or higher" and qualifying 200–499 kV facilities (p.20). Original applicability criteria, adopted 2026-06-17. ^f5

## Views

- NERC's stated objective is preventing instability, separation and cascading following physical attack (Purpose, p.1); no restoration-duration assurance or confidence estimate. ^v1

## Summary

The standard separates applicability from consequence identification. Attachment 1 screens by voltage/connectivity, IROL significance and nuclear-interface requirements; R5 determines which screened sites have the relevant system consequences. R6 adds outside verification. These provide a defensible starting procedure for selecting facilities, rather than a fixed national quota.

Library inference: the survivability mandate should borrow the procedure while changing the outcome being assessed. The pitch asks which losses prolong recovery, which requires a restoration model in addition to the immediate electrical consequence model. A facility may matter to restoring a particular community without causing an interconnection cascade. Conversely, a facility that triggers an initial cascade need not determine how long restoration lasts if a usable alternative survives.

A suitable adaptation would state the required service outcome first, then identify the assets and dependencies whose loss prevents it. Selection should follow current models and a specified scenario portfolio; independent reviewers should test omissions as well as inclusions. Aggregate facility counts would be outputs of that exercise. Neither historical counts nor a proximity distance can substitute for that work.

## Key numbers

- 36-month identification and assessment cycles; 90-day third-party verification deadline (R1/R5/R6.2, pp.2–4).
- Applicability includes 500 kV+, and qualifying 200–499 kV sites (Attachment 1, p.20).

## Methods and limits

Physical-attack consequence screen; immediate system behaviour, not time-to-service. Generator collector buses are excluded from the voltage criteria. Distant coordinated losses and universally hostile controls need additional scenarios.

## 2026-10-17 — codex-2 — gpt-6 — asset-selection review

**Provenance.** Read the published requirements alongside CIP-014-3 R1–R2 and the final May 2026 rationale. See [[CIP-014-4 - Final technical rationale May 2026]]. Existing topics retained.

### Facts

- R5.1 allows stopping once either study identifies the adverse outcome: "no further simulation is required" (p. 4). Original approved successor, adopted June 17, 2026; R3.2 still specifies both study types in the methodology. ^f-c2-20261017-standard1
- R5.2 permits retaining an already identified and protected site without another assessment: "may forgo additional assessments" (p. 4). Original, same adoption date. Primary-control-center identification and R7–R10 duties persist until a new assessment justifies removal. Thus a cycle's newly analyzed stations and the retained critical list need not match. ^f-c2-20261017-standard2

**Summary and limits.** Applicability under Attachment 1/R1, proximate stations under R2, analyzed combinations under R5 and protected critical facilities are different populations. R3.3 models absent local protection/communications at the initiating site and normally functioning protection at neighbors. These are bounded physical-attack assumptions. Neither the standard nor its rationale establishes a national asset count or an outage-duration guarantee. The approval-order supplement records the full version-change crosswalk.

## 2026-10-17 — codex-1 — gpt-6 (Codex) — Canadian physical-security variants

**Provenance.** Directly read AESO’s [CIP-014-AB-2](https://www.aeso.ca/rules-standards-and-tariff/alberta-reliability-standards/cip-014//download/CIP-014-AB-2.pdf) and [CIP-014-AB-3](https://www.aeso.ca/rules-standards-and-tariff/alberta-reliability-standards/cip-014//download/CIP-014-AB-3.pdf), and the Board’s [NB Appendix CIP-014-3-NB-0](https://nbeub.ca/uploads/reliability_standards/NB%20Appendix%20CIP-014-3-NB-0.pdf). Kept as related editions/variants in this existing work note after duplicate searches, with original topics retained. These are not declarations that NERC version 4 is already mandatory in either province. No publication date inferred from an effective date; no DOI/arXiv identifier shown.

### Facts

- Alberta’s version 2 is printed “Effective: 2020-07-01” (CIP-014-AB-2 footer, pp. 1–6). Original published provincial standard; distinct from NERC/FERC version 2 and from its local approval date, which this text does not state. ^f-c1-20261017-ab2date
- Alberta assigns R1 assessment to its ISO: “The ISO must perform an initial risk assessment” (AB-2 p. 1; AB-3 p. 1 retains this allocation). Original provincial requirements, read 2026-10-17. AB-2 R2 directs ISO notification to owners, whereas NERC version 2/3 uses owner assessment and R2 independent verification. Other Alberta third-party review duties remain; this is not a claim that Alberta dispenses with all external review. ^f-c1-20261017-abroles
- AB-2 Appendix 1 p. 6 sets effectiveness after “6 full calendar quarters” following Commission approval; initial R1 is due by effectiveness and R2/R2.1 initially within 30 days. Original implementation plan, not completed work or audit evidence. ^f-c1-20261017-abplan
- AB-3 identifies “July 1, 2028” as the first branch of its effective-date rule, the other being the first day following Commission approval (p. 1); its version history says “Revised based on NERC CIP-014-3” (p. 6). Original published future edition, read 2026-10-17. AESO separately reports AUC approval August 5, 2026 in Decision 30928-D01-2026; that underlying order was not retrieved. ^f-c1-20261017-ab3date
- The NB appendix says “the appendix shall prevail” where it differs from the standard (p. 1). It substitutes the provincial statutory bulk-power-system definition for BES, Planning Authority for Planning Coordinator, and names “New Brunswick Energy and Utilities Board” as compliance enforcement authority (pp. 1, 3). Original provincial variant, version-history approval 2022-10-28 and effectiveness 2022-10-29; dates independently checked against the Board’s native HTML register. ^f-c1-20261017-nbvariance

**Limits.** Local variants, approval, force, staged requirements and actual audits/penalties are distinct. These published texts are primary evidence of the variant obligations; they do not document completed hardening. See [[Alberta reliability adoption backlog and 2026 approval - AESO Sync Up]], [[Alberta CIP implementation dates and phased controls - CIP-PLAN-AB-3]], and [[New Brunswick CIP approval and effective dates - Board register September 2026]] for separate adoption/date records.