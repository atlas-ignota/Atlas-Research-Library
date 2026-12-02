---
type: topic
title: "Patient harm and care disruption during healthcare cyberattacks"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-11-05
written-by: "gpt-6 (Codex)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Patient harm and care disruption during healthcare cyberattacks

**Scope.** Clinical disruption, patient-harm investigations and outcome studies during Ascension, Synnovis, Irish and neighboring-hospital ransomware events, with NHS WannaCry as a comparison. [[Shared-provider compromise and cascading service failure]] covers dependency architecture; [[Service restoration and backup readiness after infrastructure failures]] covers technical recovery; [[Incident-reporting completeness and surveillance denominators]] covers measurement methods.

**Read this first.** This topic organizes the linked library source notes and their recorded reading limits; primary publications were not independently rechecked in this organizer run.

## Overview

- **A verified institutional contribution to death differs from an unverified allegation.** King's reported investigation and DHSC acknowledge the Synnovis attack as a contributing factor; Ascension clinician allegations lack inspected records ([Martin f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20death%20investigation%20confirmation%20-%20The%20Record%20June%202025.md), [DHSC f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20long-term%20patient%20safety%20-%20DHSC%20parliamentary%20answer%20July%202026.md), [KFF f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Ascension%20clinician%20reports%20of%20near%20misses%20and%20harm%20-%20KFF%20June%202024.md)).

- **Clinical studies have different outcome and denominator limits.** Adjacent hospitals show worse survival among a small arrest cohort without significant admission-normalized arrest incidence; Irish hip-fracture data show delayed surgery with changed record-entry practice ([Pham et al. f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Cardiac%20arrest%20outcomes%20at%20hospitals%20adjacent%20to%20ransomware%20-%20Pham%202024.md), [McCarthy et al. f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Irish%20hip%20fracture%20care%20standards%20after%20cyberattack%20-%20McCarthy%202026.md)). Abbou’s single-hospital account also retains below-baseline surgical emergency admissions after week X+8 despite staged IT restoration. [Hospital cyberattack f2-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Hillel%20Yaffe%20Cyber%20Recovery%20-%20Release%20Gates%20and%20Clinical%20Activity%20Limits.md)

- **A narrow mortality null result is not a finding of zero patient harm.** WannaCry's no-significant-difference result concerns deaths in A&E, alongside reduced admissions and missing morbidity ascertainment ([Ghafur et al. f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/WannaCry%20patient%20activity%20and%20mortality%20-%20Ghafur%202019.md)).

- **Reports, coded harms and patients are different units.** Synnovis panels and the 2026 systematic review aggregate reports/descriptions with ascertainment limits, rather than complete independently verified victim counts ([ICB July/October f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20patient%20harm%20panels%20-%20South%20East%20London%20ICB%20October%202024.md), [Straw et al. f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Patient%20harms%20during%20hospital%20cyberattacks%20-%20systematic%20review%202026.md)).

## Facts

### Ascension disruption and disputed harm

- Ascension's May 9, 2024 statement dates unusual activity to May 8 and acknowledges clinical-operation disruption while assessing impact/duration. Its safe-care assurance is an operator statement without a harm/death count ([Ascension 2024 f1-f2, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Ascension%20clinical%20disruption%20acknowledgment%20-%20May%202024.md)).
- KFF's named nurses describe intercepted medication errors, while anonymous clinicians allege a wrong-drug event and a death. Reporters could not inspect records to verify those claims; near misses are not administered doses or an adjudicated death total ([Pradhan and Wells 2024 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Ascension%20clinician%20reports%20of%20near%20misses%20and%20harm%20-%20KFF%20June%202024.md)).

### Clinical studies and ascertainment limits

- Hacking Acute Care interviews nine people from four organizations among twenty-five invited institutions. It establishes no directly linked patient-harm case and says no root-cause analyses were performed; that is an ascertainment limit rather than evidence no harm occurred ([van Boven et al. 2024 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Hacking%20Acute%20Care%20-%20qualitative%20hospital%20ransomware%20study.md)).
- Pham and colleagues study seventy-eight arrests at two untargeted hospitals across three twenty-eight-day windows. Arrest counts rise from twenty-one to thirty-eight and survival falls from 9/21 to 7/38, but admission-normalized incidence does not differ significantly; diversion/crowding mechanisms remain speculative ([Pham et al. 2024 f1-f4, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Cardiac%20arrest%20outcomes%20at%20hospitals%20adjacent%20to%20ransomware%20-%20Pham%202024.md)).
- McCarthy and colleagues report matched hip-fracture surgery within forty-eight hours falling from 75.3% to 69.5% after the Irish attack. Their abstract gives full-year pressure ulcers 2.1% to 3.3%, differing from a later review, and notes retrospective post-attack entry ([McCarthy et al. 2026 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Irish%20hip%20fracture%20care%20standards%20after%20cyberattack%20-%20McCarthy%202026.md)).
- Ghafur and colleagues' WannaCry analysis finds no significant difference in average daily A&E deaths per trust, while infected hospitals have about 6% fewer daily admissions in the attack week. The mortality outcome excludes many delayed/nonfatal harms and may be affected by disabled reporting ([Ghafur et al. 2019 f1-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/WannaCry%20patient%20activity%20and%20mortality%20-%20Ghafur%202019.md)).
- Straw and colleagues review fifty-nine studies and combine 132 coded harm descriptions with 184 Reddit posts to make 316 descriptions. Those are not 316 verified patients, and the review explicitly cannot estimate specialty-specific harm magnitude or probability ([Straw et al. 2026 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Patient%20harms%20during%20hospital%20cyberattacks%20-%20systematic%20review%202026.md)).

- Abbou and colleagues report surgical emergency admissions still below baseline after week X+8, despite staged IT recovery; they identify EMR, laboratory and imaging-system restoration as central to resumed clinical activity. This single-hospital retrospective reports activity recovery, without a verified patient-harm count. [Hospital cyberattack 2024 f2-f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Hillel%20Yaffe%20Cyber%20Recovery%20-%20Release%20Gates%20and%20Clinical%20Activity%20Limits.md)

### Synnovis reporting, investigation and attribution

- The ICB's July 17, 2024 minutes record over 250 reported incidents and weekly panels; its October account discusses potential future harms. Initial reports, investigated harm and unique affected patients have no common count in these passages ([SEL ICB October 2024 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20patient%20harm%20panels%20-%20South%20East%20London%20ICB%20October%202024.md)).
- The April 2025 pack's January 29 minutes say moderate harms had been identified. Its no-further-quarter-three-incidents statement concerns new reporting, while review of earlier reports continued; it does not establish zero harm ([SEL ICB April 2025 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20moderate%20harm%20discussion%20-%20South%20East%20London%20ICB%20April%202025.md)).
- The Independent relays NHS/HSJ reporting of nearly six hundred incidents with care harmed in 170 and a one-severe/fourteen-moderate breakdown as of June 18, 2025. The underlying register and patient-deduplication method were not read ([Pickover 2025 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20reported%20harm%20severity%20counts%20-%20Independent%20June%202025.md)).
- King's tells The Record in June 2025 that an investigation found several contributing factors to a death, including a delayed blood-test result caused by the attack. The investigation itself and death date are not public in the retained account ([Martin 2025 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20death%20investigation%20confirmation%20-%20The%20Record%20June%202025.md)).
- DHSC's July 3, 2026 answer confirms the attack contributed to a patient's death and describes escalation of newly identified moderate-or-greater harms. It does not add a second death or publish updated severity totals ([DHSC 2026 f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20long-term%20patient%20safety%20-%20DHSC%20parliamentary%20answer%20July%202026.md)).

## Views

## Contradictions

The primary Irish abstract gives pressure ulcers at 3.3% while the later review gives 3.1%; the notes do not resolve the discrepancy. Provider safety assurances, unverified clinician allegations and institutional contributing-factor findings also have different evidential status ([McCarthy f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Irish%20hip%20fracture%20care%20standards%20after%20cyberattack%20-%20McCarthy%202026.md), [Straw review](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Patient%20harms%20during%20hospital%20cyberattacks%20-%20systematic%20review%202026.md), [Ascension](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Ascension%20clinical%20disruption%20acknowledgment%20-%20May%202024.md), [KFF](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Ascension%20clinician%20reports%20of%20near%20misses%20and%20harm%20-%20KFF%20June%202024.md), [King's account](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20death%20investigation%20confirmation%20-%20The%20Record%20June%202025.md)).

## Key numbers

Numbers retain their source, period, unit and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

Complete delayed-harm ascertainment, independently accessible investigation records, case deduplication and comparable clinical controls remain incomplete. The records do not support a pooled cyber-attributable death count or an estimate of the effect of a particular continuity measure.

## Sources

- [Ransomware Cyberattack Associated With Cardiac Arrest Incidence and Outcomes at Untargeted, Adjacent Hospitals](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Cardiac%20arrest%20outcomes%20at%20hospitals%20adjacent%20to%20ransomware%20-%20Pham%202024.md) · tier 1 · paper · 2024
- [Unveiling Patient-Level Harms and At-Risk Clinical Groups During Hospital Cyberattacks: Systematic Review of Global Case Studies and Social Media Data](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Patient%20harms%20during%20hospital%20cyberattacks%20-%20systematic%20review%202026.md) · tier 1 · paper · 2026
- [A retrospective impact analysis of the WannaCry cyberattack on the NHS](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/WannaCry%20patient%20activity%20and%20mortality%20-%20Ghafur%202019.md) · tier 1 · paper · 2019
- [When all computers shut down: the clinical impact of a major cyber-attack on a general hospital](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/Hillel%20Yaffe%20Cyber%20Recovery%20-%20Release%20Gates%20and%20Clinical%20Activity%20Limits.md) · tier 1 · paper · 2024

- [Network Interruption Update](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Ascension%20clinical%20disruption%20acknowledgment%20-%20May%202024.md) · tier 3 · webpage · 2024
- [Experts: US Hospitals Prone to Cyberattacks Like One That Hurt Patient Care at Ascension](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Ascension%20clinician%20reports%20of%20near%20misses%20and%20harm%20-%20KFF%20June%202024.md) · tier 2 · article · 2024
- [Hacking Acute Care: A Qualitative Study on the Health Care Impacts of Ransomware Attacks Against Hospitals](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Hacking%20Acute%20Care%20-%20qualitative%20hospital%20ransomware%20study.md) · tier 2 · paper · 2024
- [The effect of a national healthcare cyberattack on the Irish hip fracture standards](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Irish%20hip%20fracture%20care%20standards%20after%20cyberattack%20-%20McCarthy%202026.md) · tier 2 · paper · 2026
- [Ransomware attack contributed to patient’s death, says Britain’s NHS](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20death%20investigation%20confirmation%20-%20The%20Record%20June%202025.md) · tier 2 · article · 2025
- [Written question 13479: long-term patient safety impact of the Synnovis ransomware attack](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20long-term%20patient%20safety%20-%20DHSC%20parliamentary%20answer%20July%202026.md) · tier 2 · testimony · 2026
- [NHS South East London Integrated Care Board: meeting in public, 16 April 2025](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20moderate%20harm%20discussion%20-%20South%20East%20London%20ICB%20April%202025.md) · tier 3 · report · 2025
- [NHS South East London Integrated Care Board: meeting in public, 16 October 2024](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20patient%20harm%20panels%20-%20South%20East%20London%20ICB%20October%202024.md) · tier 2 · report · 2024
- [170 patients harmed as a result of cyber attack](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/Synnovis%20reported%20harm%20severity%20counts%20-%20Independent%20June%202025.md) · tier 2 · article · 2025