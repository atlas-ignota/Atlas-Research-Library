---
type: topic
title: "Incident severity scoring and crisis escalation"
areas: ["AI security and control"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Incident severity scoring and crisis escalation

**Scope.** Severity scales, incident types, reassessment and the rules linking classifications to coordinated response, including NCISS, INES and EU crisis frameworks. Neighbours: [[Incident report fields and coding reliability]], [[Government doctrine and ownership of AI incident response]] and [[International hazard notification and verification]].

**Read this first.** This organizes library source notes. Their reading scope, edition, attribution and verification limits apply; this organizer did not reread the underlying publications or reproduce their results.

## Overview

- **CISA defines NCISS as an eight-input weighted arithmetic mean normalized to 0-100; weights and values depend on the organization's assessment process.** [CISA National Cyber Incident Scoring System (NCISS) f1](../sources/AI%20security%20and%20control/2026-10-17/CISA%20National%20Cyber%20Incident%20Scoring%20System.md)

- **The July 2016 White House fact sheet calls cyber incidents at severity level three or above significant; forming a Unified Coordination Group has further conditions, and the public schema is not a per-level resource or notification schedule.** [Cyber Incident Severity Schema f8](../sources/AI%20security%20and%20control/2026-10-17/Cyber%20Incident%20Severity%20Schema%20-%20White%20House%202016.md)

- **The INES manual selects the highest rating across people/environment, facility barriers/controls and defence in depth; defence-in-depth-only events stop at level 3, and release boundaries are deliberately approximate.** [INES: The International Nuclear and Radiological Event Scale User’s Manual, 2008 Edition f9](../sources/AI%20security%20and%20control/2026-10-17/INES%20User%20Manual%20-%202008%20edition%2C%20emended%202013.md)

- **ENISA's 2016 guide repeats some unnamed CSIRTs' estimate that about 20% of incidents are re-categorized, meaning incident type rather than severity; no incident denominator, period or sampling frame is supplied.** [A good practice guide of using taxonomies in incident prevention and detection. f2](../sources/AI%20security%20and%20control/2026-10-17/ENISA%20using%20taxonomies%20-%20Re-categorisation%20estimate%202016.md)

## Facts

### Published severity ladders and assigned responders

- NCSC's August 2023 account describes six UK cyber-incident severity levels established in 2018, with NCSC Incident Management triaging and only counterpart UK law-enforcement operational teams permitted to categorize outside NCSC; this is a conventional cyber-response precedent. [Categorising UK cyber incidents f1](../sources/AI%20security%20and%20control/2026-10-17/Categorising%20UK%20cyber%20incidents%20-%20NCSC.md)

### Scores support prioritization without eliminating analyst judgment

- CISA defines NCISS as an eight-input weighted arithmetic mean normalized to 0-100; weights and values depend on the organization's assessment process. [CISA National Cyber Incident Scoring System (NCISS) f1](../sources/AI%20security%20and%20control/2026-10-17/CISA%20National%20Cyber%20Incident%20Scoring%20System.md)

- CISA's FY2023 report expects NCISS scores to change as information emerges and combines them with an Engagement Risk Matrix when prioritizing services; it supplies no count of revised initial scores. [Threat Hunting: Fiscal Year 2023 Report to Congress f3](../sources/AI%20security%20and%20control/2026-10-17/CISA%20Threat%20Hunting%20-%20FY2023%20report%20and%20NCISS%20distribution.md)

### Harm annotation and operational response triggers differ

- CSETv0 describes overall harm severity as an estimate, including near harms; its public field definition assigns no level-specific response, notification clock or convening authority. [CSETv0 Charts: Overall severity of harm v1](../sources/AI%20security%20and%20control/2026-10-17/CSETv0%20-%20Overall%20severity%20of%20AI%20harm.md)

### Severity thresholds and crisis coordination have different conditions

- The July 2016 White House fact sheet calls cyber incidents at severity level three or above significant; forming a Unified Coordination Group has further conditions, and the public schema is not a per-level resource or notification schedule. [Cyber Incident Severity Schema f8](../sources/AI%20security%20and%20control/2026-10-17/Cyber%20Incident%20Severity%20Schema%20-%20White%20House%202016.md)

- The 2017 EU cyber blueprint uses a qualitative threshold of disruption beyond one state's capacity or significant effects across at least two states requiring timely Union political coordination; it does not give a numerical casualty, loss or duration cutoff. [Commission Recommendation (EU) 2017/1584 of 13 September 2017 on coordinated response to large-scale cybersecurity incidents and crises f1](../sources/AI%20security%20and%20control/2026-10-17/EU%20coordinated%20cyber%20incident%20response%20Blueprint%20-%20Recommendation%202017-1584.md)

- The Council's adopted 6 June 2025 cyber-crisis recommendation says it is intended to replace the 2017 blueprint; the older coordination architecture should therefore retain its historical edition rather than stand as the complete current design. [Council Recommendation of 6 June 2025 on an EU blueprint for cyber crisis management f1](../sources/AI%20security%20and%20control/2026-10-17/EU%20cyber%20crisis%20management%20Blueprint%20-%20Council%20Recommendation%202025.md)

- PPD-41 requires formation of a Cyber Unified Coordination Group through specified high-level direction, requests from at least two regular agencies, or qualifying catastrophic critical-infrastructure circumstances. Its 2016 formation rule therefore cannot be reduced to incident severity level alone. [White House 2016 f4](../sources/AI%20security%20and%20control/2026-10-17/PPD-41%20-%20United%20States%20Cyber%20Incident%20Coordination.md).

### Incident-type revisions are not severity re-ratings

- ENISA's 2016 guide repeats some unnamed CSIRTs' estimate that about 20% of incidents are re-categorized, meaning incident type rather than severity; no incident denominator, period or sampling frame is supplied. [A good practice guide of using taxonomies in incident prevention and detection. f2](../sources/AI%20security%20and%20control/2026-10-17/ENISA%20using%20taxonomies%20-%20Re-categorisation%20estimate%202016.md)

### Rating rules and provisional reassessment

- The INES manual selects the highest rating across people/environment, facility barriers/controls and defence in depth; defence-in-depth-only events stop at level 3, and release boundaries are deliberately approximate. [INES: The International Nuclear and Radiological Event Scale User’s Manual, 2008 Edition f9](../sources/AI%20security%20and%20control/2026-10-17/INES%20User%20Manual%20-%202008%20edition%2C%20emended%202013.md)

- Japan’s Fukushima account links initial INES level 3 to a 16:36 equipment-status determination on March 11; it does not state that the rating itself was issued at that exact time. [Report of Japanese Government to the IAEA Ministerial Conference on Nuclear Safety: The Accident at TEPCO’s Fukushima Nuclear Power Stations f1](../sources/AI%20security%20and%20control/2026-10-17/Japan%20report%20to%20IAEA%202011%20-%20INES%20chronology%20in%20summary.md)

- Orano's 2024 reporting edition counts one safety-authority-requested upward event reclassification in 2024, compared with three in 2023. The corporate administrative count covers its stated activities and some work for other operators; it does not measure all INES changes or disagreements. [Orano 2025 f1](../sources/AI%20security%20and%20control/2026-10-17/Orano%20General%20Inspectorate%20Annual%20Report%202024%20-%20INES%20re-ratings.md).
- IAEA's 2014 INES communication guidance permits an at-least rating when uncertainty spans possible severity levels. It separates unavailable information from an established lower bound and recommends that warnings and protective actions proceed independently; provisional classification is therefore not a prerequisite for protection [IAEA 2014 f2](../sources/AI%20security%20and%20control/2026-10-17/The%20Use%20of%20INES%20for%20Event%20Communication%20-%202014.md).

## Views

## Contradictions

## Key numbers

## Open questions

## Gaps

A severity label, incident-type correction and response-priority decision are different endpoints. Comparable misclassification/revision rates and effects on operational response remain missing.

## Sources

- [Categorising UK cyber incidents](../sources/AI%20security%20and%20control/2026-10-17/Categorising%20UK%20cyber%20incidents%20-%20NCSC.md) · tier 1 · webpage · 2023
- [CISA National Cyber Incident Scoring System (NCISS)](../sources/AI%20security%20and%20control/2026-10-17/CISA%20National%20Cyber%20Incident%20Scoring%20System.md) · tier 1 · report · undated
- [Commission Recommendation (EU) 2017/1584 of 13 September 2017 on coordinated response to large-scale cybersecurity incidents and crises](../sources/AI%20security%20and%20control/2026-10-17/EU%20coordinated%20cyber%20incident%20response%20Blueprint%20-%20Recommendation%202017-1584.md) · tier 1 · legislation · 2017
- [Cyber Incident Severity Schema](../sources/AI%20security%20and%20control/2026-10-17/Cyber%20Incident%20Severity%20Schema%20-%20White%20House%202016.md) · tier 1 · report · 2016
- [INES: The International Nuclear and Radiological Event Scale User’s Manual, 2008 Edition](../sources/AI%20security%20and%20control/2026-10-17/INES%20User%20Manual%20-%202008%20edition%2C%20emended%202013.md) · tier 1 · report · 2013
- [Presidential Policy Directive -- United States Cyber Incident Coordination](../sources/AI%20security%20and%20control/2026-10-17/PPD-41%20-%20United%20States%20Cyber%20Incident%20Coordination.md) · tier 1 · legislation · 2016
- [Threat Hunting: Fiscal Year 2023 Report to Congress](../sources/AI%20security%20and%20control/2026-10-17/CISA%20Threat%20Hunting%20-%20FY2023%20report%20and%20NCISS%20distribution.md) · tier 1 · report · 2023
- [A good practice guide of using taxonomies in incident prevention and detection.](../sources/AI%20security%20and%20control/2026-10-17/ENISA%20using%20taxonomies%20-%20Re-categorisation%20estimate%202016.md) · tier 2 · report · 2016
- [CSETv0 Charts: Overall severity of harm](../sources/AI%20security%20and%20control/2026-10-17/CSETv0%20-%20Overall%20severity%20of%20AI%20harm.md) · tier 2 · webpage · undated
- [General Inspectorate Annual Report: 2024 Edition](../sources/AI%20security%20and%20control/2026-10-17/Orano%20General%20Inspectorate%20Annual%20Report%202024%20-%20INES%20re-ratings.md) · tier 2 · report · 2025
- [Report of Japanese Government to the IAEA Ministerial Conference on Nuclear Safety: The Accident at TEPCO’s Fukushima Nuclear Power Stations](../sources/AI%20security%20and%20control/2026-10-17/Japan%20report%20to%20IAEA%202011%20-%20INES%20chronology%20in%20summary.md) · tier 2 · report · 2011
- [The Use of the International Nuclear and Radiological Event Scale (INES) for Event Communication: Guidelines and Good Practices for Setting up a National Framework on the Effective Use of INES for Event Communication](../sources/AI%20security%20and%20control/2026-10-17/The%20Use%20of%20INES%20for%20Event%20Communication%20-%202014.md) · tier 2 · report · 2014
- [Council Recommendation of 6 June 2025 on an EU blueprint for cyber crisis management](../sources/AI%20security%20and%20control/2026-10-17/EU%20cyber%20crisis%20management%20Blueprint%20-%20Council%20Recommendation%202025.md) · tier 3 · legislation · 2025
