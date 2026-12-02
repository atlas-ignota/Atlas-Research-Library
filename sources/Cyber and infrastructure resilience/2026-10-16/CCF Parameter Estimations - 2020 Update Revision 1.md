---
type: "source"
kind: "report"
title: "CCF Parameter Estimations, 2020 Update"
author: ["Ma, Zhegang","Kvarfordt, Kellie J."]
issued: 2022-08
publisher: "Idaho National Laboratory,prepared for NRC"
link: "https://nrcoe.inl.gov/publicdocs/CCF/ccfparamest2020rev1.pdf"
report-number: "INL/EXT-21-62940, Revision 1"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# CCF Parameter Estimations, 2020 Update

## Provenance
Original report imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://nrcoe.inl.gov/publicdocs/CCF/ccfparamest2020rev1.pdf.

## Who is behind it
INL authors for NRC; regulatory-modeling perspective depends on plant reporting.

## Facts

- Complete CCF requires every grouped component degradation value, timing factor and shared-cause factor all1.0. Exact wording: "equal to 1.0" (§ 1.4.1, p.7). As of data through 2020, August 2022 revision; data through2020; Original source’s study, design or operational account; not independently replicated. ^f1
- Complete CCF averages declined from 5/year in 1997–2001to1or less/year inlasttwo grouped periods2012–2016and2017–2020. Exact wording: "one or less per year" (§ 1.4.1, p.7). As of data through 2020, August 2022 revision; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Ma and Kvarfordt warn counts cannot rank causal failure parameters: weighted degradation, timing and shared cause change estimates (pp.5–8). Important methodological caution, not measured prevention efficacy. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
This NRC-sponsored update estimates common-cause failure parameters from a regulatory operating-experience database. The imported excerpts distinguish complete failures of a component group from partial or weighted events and describe changes in the observed complete-event counts. A complete event is a defined category, not a synonym for every incident that affects several components. Grouped annual counts also differ from per-component failure parameters: degradation, timing and shared-cause weights enter the model. Revision and eligibility rules matter when comparing editions. The import did not read the entire large report or independently reclassify underlying plant records. These excerpts inform the treatment of correlated redundancy failures. They do not measure cyberattack effects, restoration time or the effectiveness of a particular defensive intervention.

## Key numbers

- Grouped complete-event averages: five/year in 1997–2001, falling to one or less/year in 2012–2016 and 2017–2020 (§ 1.4.1, p.7). These are event counts, not component failure probabilities.

## Methods and limits
The trend counts events, not per-component failure probabilities. CCF definition requires one plant/system and excludes cross-boundary causes (p.1). Revision 1 corrects ineligible single-pump configurations (p.xiii). No cyber experiment or restoration clock.
