---
type: topic
title: "Nuclear reactor shutdown reliability and common-cause failure"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Nuclear reactor shutdown reliability and common-cause failure

**Scope.** Demanded reactor trips, diverse automatic/manual actuator paths, incomplete rod insertion, physical shutdown versus verified state, common-cause dependencies, and post-Salem architecture, testing and evidence-preservation measures. Keeps observed demand records, component fault-tree outputs, modeled human backup and historical regulatory positions distinct. Nuclear security and weapon use-control are outside scope; [[Restart authorization and organizational safety recovery]] covers wider permission and organizational recovery.

**Read this first.** These are attributed readings of existing library source notes, including the parallel reading summaries reviewed by this organizer. Original publications were not reopened here; their source notes preserve edition, reading scope, verification status and uncertainty.

## Overview

- **Salem's manual recovery bypassed failed automatic actuators.** NRC reconstructs manual scrams 3.6 seconds and about 25 seconds after the two February 1983 automatic demands; manual switching also energized shunt attachments, unlike the failed automatic UV-only route. These are event-specific intervention clocks ([NRC 1983 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Salem%20automatic%20trip%20failures%20-%20NUREG-0977.md)).
- **Incomplete final actuation and delayed verification do not establish continuing criticality.** Browns Ferry's approximately 15 minutes ends at all rods fully inserted; LaSalle's operator later concluded immediate shutdown despite incomplete indications and a much later emergency exit ([NRC 1980 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Browns%20Ferry%20partial%20scram%20-%20NRC%20Bulletin%2080-17.md); [Exelon 2006 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/LaSalle%20partial%20rod%20insertion%20and%20shutdown%20verification%20-%20LER%202006-001.md)).
- **The ATWS rule imposed specific prevention and mitigation paths.** NRC required vendor- and reactor-specific diversity, including PWR feedwater/turbine-trip paths, CE/B&W diverse scram and BWR alternate rod injection; it encouraged rather than mandated the reliability-assurance programme ([NRC 1984 f2–f7](../sources/AI%20security%20and%20control/2026-10-19/ATWS%20rule%20-%2010%20CFR%2050.62%20final%20rule%201984.md)).
- **Observed absence of total failures and very low modeled probabilities are different evidence.** The 1984–1995 studies record zero total failures over 1,277 GE and 1,845 Westinghouse unplanned trips, while their component models depend heavily on common-cause assumptions and exclude named ATWS backup systems ([Eide et al. 1999 f1–f5](../sources/AI%20security%20and%20control/2026-10-19/General%20Electric%20RPS%20reliability%201984-1995%20-%20NUREG%20CR-5500%20Volume%203.md); [Eide et al. 1999 f1–f5](../sources/AI%20security%20and%20control/2026-10-19/Westinghouse%20RPS%20reliability%201984-1995%20-%20NUREG%20CR-5500%20Volume%202.md)).
- **Post-trip understanding was an explicit restart safeguard.** The Salem follow-up required criteria and preserved evidence for restart review alongside separate tests of diverse actuation; its action programme, later implementation claims and 1992 relaxation have different statuses ([NRC 1983 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Salem%20licensee%20and%20staff%20actions%20-%20NUREG-1000%20Volume%202.md); [NRC 1983/1992 f1–f6](../sources/AI%20security%20and%20control/2026-10-19/Salem%20required%20actions%20-%20Generic%20Letter%2083-28.md)).

## Facts

### Required architecture and implementation

- NRC's 1984 ATWS rule required diverse independent feedwater/turbine-trip paths for all PWRs, diverse scram for CE/B&W PWRs and alternate rod injection for BWRs; these functions and vendor boundaries differ, ARI retains rod mechanics, and the encouraged reliability-assurance programme was not mandatory ([NRC 1984 f2–f7](../sources/AI%20security%20and%20control/2026-10-19/ATWS%20rule%20-%2010%20CFR%2050.62%20final%20rule%201984.md)).
- NRC's 2003 review reports installed ATWS modifications and an automatic-scram frequency decrease from about four per reactor-year in 1983 to 0.5 since 1997 within its historical scope; the latter measures fewer initiating challenges, not conditional stop reliability or an isolated rule effect ([Raughley and Lanik 2003 f1–f4, v2](../sources/AI%20security%20and%20control/2026-10-19/ATWS%20rule%20effectiveness%20review%20-%20NUREG-1780.md)).

### Incomplete actuation and recovery

- NRC's preliminary Browns Ferry bulletin reports 76 of 185 rods incompletely inserted after the June 28, 1980 manual scram; drainage and further demands culminated in full insertion after about 15 minutes, an endpoint distinct from measured time to subcriticality ([NRC 1980 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Browns%20Ferry%20partial%20scram%20-%20NRC%20Bulletin%2080-17.md)).
- NRC's Issue 41 history attributes the Browns Ferry SDV problem to accumulated water missed by the level instruments and describes hydraulic redesign and diverse sensors; its retained statement that implementation was scheduled for 1985 does not establish that modifications were completed ([NRC Issue 41 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/BWR%20discharge%20volume%20redesign%20after%20Browns%20Ferry%20-%20NRC%20Issue%2041.md)).
- NRC's 1996 bulletin records incomplete rod insertion at South Texas and Wolf Creek, including 78 minutes until Wolf Creek's last rod bottomed; boration and available shutdown margin mean those completion clocks do not measure time to subcriticality. It distinguished requested tests/actions from a mandatory 30-day information response ([NRC 1996 f1–f5, v1](../sources/AI%20security%20and%20control/2026-10-19/Later%20rod%20insertion%20failures%20-%20NRC%20Bulletin%2096-01.md)).

### Observed demands and modeled unreliability

- The GE RPS study observed no total failures in 1,277 unplanned trips during 1984–1995, while its separate component model estimated 5.8×10^-6 per demand without manual credit; common-cause events dominate, backup-solenoid assumptions need verification, and ARI/SLCS/ATWS-RPT are excluded ([Eide et al. 1999 f1–f5](../sources/AI%20security%20and%20control/2026-10-19/General%20Electric%20RPS%20reliability%201984-1995%20-%20NUREG%20CR-5500%20Volume%203.md)).
- The Westinghouse RPS study observed no total failures in 1,845 unplanned trips during 1984–1995; its separate Analog component model estimated 2.2×10^-5 failures per demand without manual credit, with about 95% of modeled unavailability involving common-cause events. AMSAC is excluded and manual-backup sensitivities assume human performance ([Eide et al. 1999 f1, f3–f6](../sources/AI%20security%20and%20control/2026-10-19/Westinghouse%20RPS%20reliability%201984-1995%20-%20NUREG%20CR-5500%20Volume%202.md)).

### Shared dependencies and incomplete testing

- NRC's Harris account reports successful full rod insertion despite one breaker remaining closed, discovered about 22 seconds after the 1991 trip; a shared card defeated both UV and shunt actuation, and manual post-maintenance cycling had omitted testing of the automatic path. The notice imposed no specific action or response ([NRC 1991 f1–f5](../sources/AI%20security%20and%20control/2026-10-19/Harris%20trip%20breaker%20failure%20-%20NRC%20Information%20Notice%2085-18%20Supplement%201.md)).

### Physical stopping and verified state

- Exelon's LaSalle LER reports three incomplete-rod indications after the February 2006 scram and a misleading computer-state reset, but its retrospective analysis concludes the reactor was fully shut down immediately; the 0427 emergency exit marks verification rather than four hours of continued criticality ([Exelon 2006 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/LaSalle%20partial%20rod%20insertion%20and%20shutdown%20verification%20-%20LER%202006-001.md)).

### Evidence age and model boundaries

- INL's 2020-update compilation explicitly reuses 1984–1995 system-study data for trip-breaker baselines and other selected RPS components; its 2021 publication is not a new whole-system sample, and breaker mechanism, shunt and undervoltage components remain separate model inputs ([Ma et al. 2021 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/RPS%20component%20baselines%20in%20the%202020%20industry-average%20update.md)).

### Salem automatic failures and manual recovery

- NRC's Salem task force reconstructs manual scrams 3.6 seconds and about 25 seconds after failed automatic demands on February 22 and 25, 1983; manual switching also energized the diverse shunt attachments, while common binding affected both UV latches. These are event-specific intervention intervals, not fleet response-time or neutron-power latency distributions ([NRC 1983 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Salem%20automatic%20trip%20failures%20-%20NUREG-0977.md)).

### Post-trip evidence and restart review

- NRC's Salem generic review found the first failed automatic scram could have been recognized before restart and that first-out evidence had been cleared; it called for systematic documented review and warned against assuming operators always respond within 30 seconds under less favorable conditions ([NRC 1983 f1, f3, v1–v2](../sources/AI%20security%20and%20control/2026-10-19/Salem%20generic%20implications%20-%20NUREG-1000%20Volume%201.md)).
- NUREG-1000 Volume 2 records restart-acceptability criteria, preserved event evidence and independent assessment alongside automatic shunt-actuator modifications and independent testing of diverse trip paths; 120-day conformance/planning reports and negotiated implementation schedules describe a 1983 action programme, not completed fleet implementation ([NRC 1983 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Salem%20licensee%20and%20staff%20actions%20-%20NUREG-1000%20Volume%202.md)).
- GL 83-28 sought full understanding of causes and safety-equipment response before restart, automatic shunt actuation and maintenance/testing plans; NRC's 1992 supplement reported principal measures implemented but withdrew incompletely implemented life-testing/replacement positions. The review's breaker-event counts lack a demand denominator ([NRC 1983/1992 f1–f6](../sources/AI%20security%20and%20control/2026-10-19/Salem%20required%20actions%20-%20Generic%20Letter%2083-28.md)).

## Views

## Contradictions

## Key numbers

Numerical claims retain their units, cohorts, periods and status in the source-specific bullets.

## Open questions

## Gaps

- Newer independent whole-system demand data beyond the repeatedly reused 1984–1995 baselines.
- Verified final implementation/closure of Browns Ferry SDV redesign, as distinct from the retained 1985 schedule.
- Plant-specific backup boundaries and shutdown-verification clocks under severe full-power transients; the cited low-power manual successes do not establish general operator performance.

## Sources
- [Reduction of Risk from Anticipated Transients Without Scram (ATWS) Events for Light-Water-Cooled Nuclear Power Plants](../sources/AI%20security%20and%20control/2026-10-19/ATWS%20rule%20-%2010%20CFR%2050.62%20final%20rule%201984.md) · tier 1 · legislation · 1984
- [Failure of 76 of 185 Control Rods to Fully Insert During a Scram at a BWR](../sources/AI%20security%20and%20control/2026-10-19/Browns%20Ferry%20partial%20scram%20-%20NRC%20Bulletin%2080-17.md) · tier 1 · report · 1980
- [Reliability Study: General Electric Reactor Protection System, 1984–1995](../sources/AI%20security%20and%20control/2026-10-19/General%20Electric%20RPS%20reliability%201984-1995%20-%20NUREG%20CR-5500%20Volume%203.md) · tier 1 · report · 1999
- [NRC Fact-Finding Task Force report on the ATWS event at Salem Nuclear Generating Station, Unit 1, on February 25, 1983](../sources/AI%20security%20and%20control/2026-10-19/Salem%20automatic%20trip%20failures%20-%20NUREG-0977.md) · tier 1 · report · 1983
- [Generic Implications of ATWS Events at the Salem Nuclear Power Plant: Generic Implications](../sources/AI%20security%20and%20control/2026-10-19/Salem%20generic%20implications%20-%20NUREG-1000%20Volume%201.md) · tier 1 · report · 1983
- [Generic implications of ATWS events at the Salem Nuclear Power Plant. Licensee and staff actions](../sources/AI%20security%20and%20control/2026-10-19/Salem%20licensee%20and%20staff%20actions%20-%20NUREG-1000%20Volume%202.md) · tier 1 · report · 1983
- [Reliability Study: Westinghouse Reactor Protection System, 1984–1995](../sources/AI%20security%20and%20control/2026-10-19/Westinghouse%20RPS%20reliability%201984-1995%20-%20NUREG%20CR-5500%20Volume%202.md) · tier 1 · report · 1999
- [Regulatory Effectiveness of the Anticipated Transient Without Scram Rule](../sources/AI%20security%20and%20control/2026-10-19/ATWS%20rule%20effectiveness%20review%20-%20NUREG-1780.md) · tier 2 · report · 2003
- [Issue 41: BWR Scram Discharge Volume Systems](../sources/AI%20security%20and%20control/2026-10-19/BWR%20discharge%20volume%20redesign%20after%20Browns%20Ferry%20-%20NRC%20Issue%2041.md) · tier 3 · report
- [Failures of Undervoltage Output Circuit Boards in the Westinghouse-Designed Solid State Protection System](../sources/AI%20security%20and%20control/2026-10-19/Harris%20trip%20breaker%20failure%20-%20NRC%20Information%20Notice%2085-18%20Supplement%201.md) · tier 2 · report · 1991
- [Three Control Rods Fail to Indicate Fully Inserted Following Automatic Reactor Scram](../sources/AI%20security%20and%20control/2026-10-19/LaSalle%20partial%20rod%20insertion%20and%20shutdown%20verification%20-%20LER%202006-001.md) · tier 2 · report · 2006
- [Control Rod Insertion Problems](../sources/AI%20security%20and%20control/2026-10-19/Later%20rod%20insertion%20failures%20-%20NRC%20Bulletin%2096-01.md) · tier 2 · report · 1996
- [Industry-Average Performance for Components and Initiating Events at U.S. Commercial Nuclear Power Plants: 2020 Update](../sources/AI%20security%20and%20control/2026-10-19/RPS%20component%20baselines%20in%20the%202020%20industry-average%20update.md) · tier 2 · report · 2021
- [Required Actions Based on Generic Implications of Salem ATWS Events](../sources/AI%20security%20and%20control/2026-10-19/Salem%20required%20actions%20-%20Generic%20Letter%2083-28.md) · tier 2 · report · 1983
