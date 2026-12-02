---
type: topic
title: "TCAS resolution-advisory authority and compliance"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# TCAS resolution-advisory authority and compliance

**Scope.** Pilot/controller authority when TCAS issues coordinated resolution advisories, the development of procedural priority, training and measured response. Neighbors are [[Automation transparency and manual fallback]], [[Safety investigation recommendations and verified follow-through]] and [[Human oversight of AI decisions and automation bias]].

**Read this first.** This organization uses library source notes. Design response times, radar classifications, retrospective pilot surveys and accident cases have different denominators; none is a general rate of human refusal of AI instructions.

## Overview

- **The Überlingen sequence involved a controller instruction before coordinated RAs.** BFU identifies contrary descent, late ATC action, inconsistent rules and organizational failures; its findings are broader than a single human-versus-machine choice ([BFU f2–f4, v2](../sources/AI%20security%20and%20control/2026-10-19/BFU%20Investigation%20Report%20-%20Ueberlingen%20collision%202002.md)).
- **ICAO procedures require following an RA over a conflicting ATC maneuver instruction, with other critical-safety exceptions.** Amendment approval, applicability and later guidance publication are separate milestones ([ICAO procedures f1–f5](../sources/AI%20security%20and%20control/2026-10-19/ICAO%20PANS-OPS%20Doc%208168%20Volume%20I%20-%20ACAS%20procedures%20and%20amendment%20dates.md); [ICAO paper f1–f4](../sources/AI%20security%20and%20control/2026-10-19/ICAO%20ACAS%20II%20amendment%20history%20-%20AN-Conf%2011-WP31%202003.md)).
- **Measured compliance depends strongly on its definition.** EUROCONTROL's Method B finds 492/894 following at eight seconds; Method A's different rule gives 391/1,032. They are alternative analyses of the same dataset ([EUROCONTROL radar f3–f6](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20pilot%20compliance%20with%20TCAS%20RAs%20-%20radar%20study%202022.md)).
- **A U.S. response model measures a weaker endpoint than full commanded-rate compliance.** Its 0.56 response probability means reaching 400 ft/min in the advised direction within 15 seconds in the filtered 2008–2016 dataset ([Londner and Moss f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Bayesian%20network%20model%20of%20pilot%20response%20to%20collision%20avoidance%20advisories%202018.md)).

## Facts

### Accident sequence and procedural change

- BFU reconstructs ATC descent instruction at 21:34:49 UTC, coordinated climb/descend RAs at 21:34:56 and collision at 21:35:32 on July 1, 2002, killing 71. Its October 2002 recommendation and May 2004 final recommendations are distinct from the intervening ICAO changes ([BFU f1–f6](../sources/AI%20security%20and%20control/2026-10-19/BFU%20Investigation%20Report%20-%20Ueberlingen%20collision%202002.md)).
- EUROCONTROL's July 2002 Safety Flash recommends following all RAs even against an opposite ATC instruction and repeats the controller's duty not to modify the flight path once notified ([Safety Flash f1–f3](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20ACAS%20II%20Bulletin%201%20-%20Follow%20the%20RA%202002.md)).
- ICAO's 2003 paper records the August 30, 2002 state letter, March 13, 2003 Annex 6 adoption and November 27 applicability. Annex 6 and PANS-OPS remain separate instruments ([ICAO 2003 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/ICAO%20ACAS%20II%20amendment%20history%20-%20AN-Conf%2011-WP31%202003.md)).
- The later Doc 8168 amendment history dates approval of Amendment 12 to June 30, 2003 and applicability to November 27. The operating text preserves an aircraft-safety exception and priority for stall, wind-shear and ground-proximity warnings ([ICAO PANS-OPS f1–f5](../sources/AI%20security%20and%20control/2026-10-19/ICAO%20PANS-OPS%20Doc%208168%20Volume%20I%20-%20ACAS%20procedures%20and%20amendment%20dates.md)).
- EUROCONTROL's October 2004 bulletin says revision work predated Überlingen and describes a contrary maneuver in February 2004 after publication. Manuals/training changes still described as prospective are not verified adoption ([Bulletin 5 f1–f5](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20ACAS%20II%20Bulletin%205%20-%20Reinforced%20rules%202004.md)).
- FAA AC 120-55C Change 1 prohibits opposite-sense maneuvering and directs an appropriate RA response over conflicting clearance, but its safe-operation/definitive-visual-acquisition qualifications differ from ICAO's post-2003 treatment ([FAA AC f1–f6](../sources/AI%20security%20and%20control/2026-10-19/FAA%20AC%20120-55C%20-%20Operational%20approval%20and%20use%20of%20TCAS%20II%202013.md)).
- The 2025 ACAS Guide reproduces ICAO/EU operational priority and controller-release rules. Its reported 55%/54% Method B rates repeat late-2010s data and are not a new 2025 survey ([ACAS Guide f1–f6](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20ACAS%20guide%202025.md)).

### Observed response, recall and training

- Londner and Moss filter U.S. terminal-radar data from 2008–2016 to 80,955 encounters. Response is at least 400 ft/min in the advised direction within 15 seconds, with 0.56 overall probability and 0.62 excluding parallel approaches; this is not full 1,500-ft/min commanded response or collision avoidance success ([Londner and Moss f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Bayesian%20network%20model%20of%20pilot%20response%20to%20collision%20avoidance%20advisories%202018.md)).
- EUROCONTROL's twelve-month European radar study classifies 1,032 initial RAs under Method A and 894 under Method B at eight seconds, falling to 803 under Method B at twelve seconds. Publication in 2022 is not the observation year; thresholds, four-second radar updates and untimestamped downlinks limit comparisons ([Radar study f1–f6](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20pilot%20compliance%20with%20TCAS%20RAs%20-%20radar%20study%202022.md)).
- The operational safety survey receives 3,800 pilot responses; 194/1,321 relevant respondents recall at least one non-followed or imprecisely followed RA. Five ATC-conflict answers are 3.8% of 131 reasons, or 6.2% after reclassification to 81. These are recall/reason denominators, not event incidence ([Safety study f1–f5](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20TCAS%20RA%20not%20Followed%20-%20Operational%20Safety%20Study%202017.md)).
- Fleming compares 18 trained pilots with 16 earlier baseline pilots in a nonrandomized simulator study. Aggregate compliance does not significantly vary, although behavior under conflicting ATC guidance becomes more consistent; repeated TOPA rates were not independently verified in the source note ([Fleming f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Developing%20a%20training%20program%20for%20TCAS%20in%20context%202013.md)).

## Views

- BFU argues that coordinated RAs should take priority because consultation and re-solving consume the remaining collision-avoidance time; organizational staffing and warning failures also contributed ([BFU v1–v2](../sources/AI%20security%20and%20control/2026-10-19/BFU%20Investigation%20Report%20-%20Ueberlingen%20collision%202002.md)).
- EUROCONTROL recommends monitoring, feedback and training while noting that some reported reasons for not following an RA can be legitimate. Its radar study did not investigate motives and calls for airborne data to compare assessment methods ([Safety study v1](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20TCAS%20RA%20not%20Followed%20-%20Operational%20Safety%20Study%202017.md); [Radar study v1–v2](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20pilot%20compliance%20with%20TCAS%20RAs%20-%20radar%20study%202022.md)).
- Londner and Moss recommend encounter-dependent response modeling; simulated risk from average response is not an observed crash-rate effect ([Londner and Moss v1–v2](../sources/AI%20security%20and%20control/2026-10-19/Bayesian%20network%20model%20of%20pilot%20response%20to%20collision%20avoidance%20advisories%202018.md)).

## Contradictions

- FAA guidance retains a definitive-visual-acquisition qualification that differs from ICAO/EU treatment; do not turn both into an unconditional universal rule ([FAA f4](../sources/AI%20security%20and%20control/2026-10-19/FAA%20AC%20120-55C%20-%20Operational%20approval%20and%20use%20of%20TCAS%20II%202013.md); [ACAS Guide f1, f6](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20ACAS%20guide%202025.md)).
- EUROCONTROL Method A's roughly 34% opposite classification versus Method B's 1% is a methodological disagreement on the same data, not an improvement over time ([Radar study f3–f6, v1](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20pilot%20compliance%20with%20TCAS%20RAs%20-%20radar%20study%202022.md)).

## Key numbers

- Expected initial response within 5 seconds and increase/reversal within 2.5 seconds are FAA operating/design expectations ([FAA f5](../sources/AI%20security%20and%20control/2026-10-19/FAA%20AC%20120-55C%20-%20Operational%20approval%20and%20use%20of%20TCAS%20II%202013.md)).
- Method B eight-second result: 492/894 following, 281 weak, 77 no response, 9 opposite, 35 excessive ([Radar study f4](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20pilot%20compliance%20with%20TCAS%20RAs%20-%20radar%20study%202022.md)).

## Open questions

No directly matching existing Q-note was identified in the targeted search.

## Gaps

Comparable contemporary airborne data, causal training effects and motive-validated noncompliance rates remain missing. Published priority and known examples of contrary action do not establish either universal compliance or ineffective regulation.

## Sources
- [Investigation Report AX001-1-2/02: Accident near Ueberlingen, 1 July 2002, Boeing B757-200 and Tupolev TU154M](../sources/AI%20security%20and%20control/2026-10-19/BFU%20Investigation%20Report%20-%20Ueberlingen%20collision%202002.md) · tier 1 · report · 2004
- [Airborne Collision Avoidance System (ACAS) Guide, edition 5.0](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20ACAS%20guide%202025.md) · tier 1 · report · 2025
- [The assessment of pilot compliance with TCAS RAs, TCAS mode selection and serviceability using ATC radar data](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20pilot%20compliance%20with%20TCAS%20RAs%20-%20radar%20study%202022.md) · tier 1 · report · 2022

- [Bayesian Network Model of Pilot Response to Collision Avoidance System Resolution Advisories](../sources/AI%20security%20and%20control/2026-10-19/Bayesian%20network%20model%20of%20pilot%20response%20to%20collision%20avoidance%20advisories%202018.md) · tier 2 · paper · 2018
- [Developing a Training Program for the Traffic Alert and Collision Avoidance System in Context](../sources/AI%20security%20and%20control/2026-10-19/Developing%20a%20training%20program%20for%20TCAS%20in%20context%202013.md) · tier 2 · report · 2013
- [ACAS II Bulletin No. 1 — Safety Flash: Follow the RA!](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20ACAS%20II%20Bulletin%201%20-%20Follow%20the%20RA%202002.md) · tier 3 · report · 2002
- [ACAS II Bulletin No. 5 — Controller and Pilot ACAS Regulation and Training](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20ACAS%20II%20Bulletin%205%20-%20Reinforced%20rules%202004.md) · tier 2 · report · 2004
- [Network Manager Operational Safety Study: TCAS RA not Followed](../sources/AI%20security%20and%20control/2026-10-19/EUROCONTROL%20TCAS%20RA%20not%20Followed%20-%20Operational%20Safety%20Study%202017.md) · tier 2 · report · 2017
- [Air Carrier Operational Approval and Use of TCAS II, AC 120-55C, Change 1](../sources/AI%20security%20and%20control/2026-10-19/FAA%20AC%20120-55C%20-%20Operational%20approval%20and%20use%20of%20TCAS%20II%202013.md) · tier 2 · standard · 2013
- [Airborne Collision Avoidance System II (ACAS II)](../sources/AI%20security%20and%20control/2026-10-19/ICAO%20ACAS%20II%20amendment%20history%20-%20AN-Conf%2011-WP31%202003.md) · tier 2 · report · 2003
- [Procedures for Air Navigation Services — Aircraft Operations, Volume I: Flight Procedures (Doc 8168), fifth edition](../sources/AI%20security%20and%20control/2026-10-19/ICAO%20PANS-OPS%20Doc%208168%20Volume%20I%20-%20ACAS%20procedures%20and%20amendment%20dates.md) · tier 2 · standard · 2006
