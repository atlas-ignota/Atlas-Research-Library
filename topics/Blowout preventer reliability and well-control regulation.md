---
type: topic
title: "Blowout preventer reliability and well-control regulation"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Blowout preventer reliability and well-control regulation

**Scope.** Subsea blowout-preventer shear-and-seal capability, emergency control paths, Macondo forensic interpretations, historical component reliability and kick cohorts, pooled SafeOCS reporting and the 2016/2019/2023 Well Control Rule. Distinguishes panel indication, transmitted command, actuation, pipe cutting and pressure sealing, as well as observed events, pressure calculations and fault-tree probabilities. These are physical last-resort-stop precedents, not measured AI shutdown results.

**Read this first.** These are attributed readings of existing library source notes, including the parallel reading summaries reviewed by this organizer. Original publications were not reopened here; their source notes preserve edition, reading scope, verification status and uncertainty.

## Overview

- **Actuation and sealing diverged at Macondo.** DNV and the Joint Investigation reconstructed displaced pipe preventing blind-shear sealing while retaining uncertainty over initial actuation timing; their evidence overlaps and DNV's March edition predates later evidence ([DNV 2011 v1–v2](../sources/AI%20security%20and%20control/2026-10-19/Deepwater%20Horizon%20BOP%20forensic%20examination%20-%20DNV%202011.md); [JIT 2011 f1, v1](../sources/AI%20security%20and%20control/2026-10-19/Macondo%20blowout%20Joint%20Investigation%20report%20-%20BOEMRE%20and%20USCG%202011.md)).
- **Historical component-event rates are not emergency failure probabilities.** SINTEF recorded 117 failures over 4,009 BOP days in the 1997–1998 cohort; its 2001 kick analysis reuses that cohort and labels its 0.125% base-case initial-closure failure probability as modeled ([Holand 1999 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Subsea%20BOP%20reliability%20Phase%20II%20-%20SINTEF%201999.md); [Holand and Skalle 2001 f1–f4, v1](../sources/AI%20security%20and%20control/2026-10-19/Deepwater%20kicks%20and%20BOP%20performance%20-%20SINTEF%202001.md)).
- **The familiar shear percentages require their tested quantity.** WEST's small 2002 rig sample mixed shop shear-and-seal outcomes with calculated depth corrections; the checked 16-of-214 threshold in its 2004 data concerns pressure required to cut, not failed field emergency demands ([WEST 2002 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Mini%20shear%20study%20-%20WEST%202002.md); [WEST 2004 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Shear%20ram%20capability%20manufacturer%20data%20-%20WEST%202004.md)).
- **Pooled reporting still lacks the total emergency-demand denominator.** SafeOCS's 2023 data-year report records 337 component events over 16,365 BOP days and identifies 51 unreported stack pulls in 2019–2023; exposure includes testing/maintenance and historic totals are revised ([BTS 2023 f1, f3, f5–f7](../sources/AI%20security%20and%20control/2026-10-19/Well%20control%20equipment%20failure%20events%202017-2023%20-%20SafeOCS.md)).
- **The assurance regime changed across editions.** BSEE's 2016 rule introduced phased shear/positioning/verification duties; 2019 retained both-rams shearing while changing testing and oversight provisions, and 2023 revised selected items again. Legal requirements alone do not measure realized safety effects ([BSEE 2016 f1–f6](../sources/AI%20security%20and%20control/2026-10-19/Well%20Control%20Rule%20as%20adopted%20-%20BSEE%202016.md); [BSEE 2019 f2–f7](../sources/AI%20security%20and%20control/2026-10-19/Well%20Control%20Rule%20revisions%20-%20BSEE%202019.md); [BSEE 2023 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Later%20Well%20Control%20Rule%20amendments%20-%20BSEE%202023.md)).

## Facts

### Component records and observed demands

- ExproSoft recorded 156 BOP-related component failures over 15,056 BOP days in 259 deployed-BOP wells selected by 2007–2009 spud dates; two reported emergency-disconnect demands cut pipe and disconnected successfully, but WAR underreporting and the tiny demand sample prevent a fleet failure-on-demand estimate ([Holand and Awan 2012 f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Deepwater%20BOP%20reliability%20and%20well%20kicks%20-%20ExproSoft%202012.md)).
- SINTEF's 1999 report records 117 component/subsystem failures across 4,009 BOP days in 83 wells on 26 rigs during 1997–1998; exposure includes preparation/testing faults rather than only emergency demands, and the 2001 kick study reuses the same cohort ([Holand 1999 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Subsea%20BOP%20reliability%20Phase%20II%20-%20SINTEF%201999.md)).

### Observations and modeled closure probabilities

- SINTEF's 2001 reanalysis of the 1999 cohort records 48 kicks and four likely associated component failures, with incomplete histories; its 0.125% base-case failure-to-close probability is a fault-tree output for initial kick control, not four failed stops out of 48 demands or a second independent sample ([Holand and Skalle 2001 f1–f4, v1](../sources/AI%20security%20and%20control/2026-10-19/Deepwater%20kicks%20and%20BOP%20performance%20-%20SINTEF%202001.md)).

### Regulatory requirements and revisions

- BSEE's August 2023 revision took effect October 23, restored ROV opening-and-closing capability on a later August 22, 2024 date, and required failure investigations to start within 90 days and finish within 120 days of initiation; these selected amendments do not establish wholesale restoration of the 2016 regime or measured safety gains ([BSEE 2023 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Later%20Well%20Control%20Rule%20amendments%20-%20BSEE%202023.md)).
- BSEE's 2016 rule required two subsea shear rams by April 2021, pipe positioning by May 2023 and 30-minute post-shear verification sealing, alongside monitoring and failure-reporting duties; the BAVO regime depended on a later approved list, so adopted requirements and future compliance clocks do not prove completed implementation ([BSEE 2016 f1–f6](../sources/AI%20security%20and%20control/2026-10-19/Well%20Control%20Rule%20as%20adopted%20-%20BSEE%202016.md)).
- BSEE's 2019 revision retained both-rams shearing but shortened verification sealing to five minutes, revised investigation clocks, replaced the never-activated BAVO-list regime with independent third parties and allowed approved 21-day testing against a 14-day default; later 2023 changes mean this is historical law, not a current consolidated endpoint ([BSEE 2019 f2–f7](../sources/AI%20security%20and%20control/2026-10-19/Well%20Control%20Rule%20revisions%20-%20BSEE%202019.md)).

### Shear-and-seal tests and pressure capability

- WEST's 2002 convenience sample had seven untested rigs and five of seven tested rigs passing the shop shear-and-seal assessment; only three of six with sufficient measurements passed the hydrostatic pressure calculation. The depth result was calculated from shop data, not six physical deepwater trials or a representative emergency failure rate ([WEST 2002 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Mini%20shear%20study%20-%20WEST%202002.md)).
- WEST's 2004 manufacturer dataset contains 214 historical shear measurements; the source-note reader's checked recalculation finds 16 required over 3,000 psi (7.48%), but those rows record cuts achieved at higher pressures, not 16 failed field emergency demands or a common pressure limit for every BOP ([WEST 2004 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Shear%20ram%20capability%20manufacturer%20data%20-%20WEST%202004.md)).

### Pooled reporting and missing demand denominators

- SafeOCS's 2022 report classifies 5.3% of 57 in-operation subsea failure events as On Demand, versus 2.7% of 489 over 2017–2022; these are rounded shares among failures, not failures per all demands, and overlapping discovery categories do not isolate complete emergency shear-and-seal events. DOI bibliography remains pending ([BTS 2022 f1–f3](../sources/AI%20security%20and%20control/2026-10-19/On-demand%20detection%20among%20WCE%20failure%20reports%20-%20SafeOCS%202022.md)).
- SafeOCS's 2023 data-year report records 337 component failure events over 16,365 BOP days (20.6 per 1,000), with maintenance/testing exposure and revised historical totals; its WAR cross-check found 51 unreported stack pulls in 2019–2023. Neither its event rate nor revised Failed on Demand label supplies all emergency demands ([BTS 2023 f1, f3, f5–f7](../sources/AI%20security%20and%20control/2026-10-19/Well%20control%20equipment%20failure%20events%202017-2023%20-%20SafeOCS.md)).

## Views

### Macondo forensic interpretations

- DNV's March 2011 reconstruction attributes the failed seal to buckled pipe trapped between blind-shear blocks; recovered controls were defective or inconsistent, and the report retained uncertainty over the initial closure route and time. This edition predates an unread addendum and later CSB evidence ([DNV 2011 f2, v1–v2](../sources/AI%20security%20and%20control/2026-10-19/Deepwater%20Horizon%20BOP%20forensic%20examination%20-%20DNV%202011.md)).
- The Joint Investigation records a disconnect panel indicating operation despite witness evidence the signal did not leave it; it retained alternative April 20/22 blind-shear activation scenarios and displaced-pipe causation drawing heavily on DNV. Missing inspection records were documented separately from any established maintenance cause of this failed shear-and-seal ([JIT 2011 f1–f3, v1](../sources/AI%20security%20and%20control/2026-10-19/Macondo%20blowout%20Joint%20Investigation%20report%20-%20BOEMRE%20and%20USCG%202011.md)).

## Contradictions

## Key numbers

Numerical claims retain their units, cohorts, periods and status in the source-specific bullets.

## Open questions

## Gaps

- All successful and failed emergency shear-and-seal demands, with well configuration and independent outcome verification.
- A reconciled dataset supporting causal evaluation of rule revisions rather than changes in reporting, exposure or annual editions.
- Later Macondo forensic addenda/CSB evidence and a current consolidated-law check beyond the historical rule editions.

## Sources
- [Reliability of Deepwater Subsea BOP Systems and Well Kicks: Unrestricted Version](../sources/AI%20security%20and%20control/2026-10-19/Deepwater%20BOP%20reliability%20and%20well%20kicks%20-%20ExproSoft%202012.md) · tier 1 · report · 2012
- [Forensic Examination of Deepwater Horizon Blowout Preventer: Volume I Final Report](../sources/AI%20security%20and%20control/2026-10-19/Deepwater%20Horizon%20BOP%20forensic%20examination%20-%20DNV%202011.md) · tier 1 · report · 2011
- [Deepwater Kicks and BOP Performance: Unrestricted version](../sources/AI%20security%20and%20control/2026-10-19/Deepwater%20kicks%20and%20BOP%20performance%20-%20SINTEF%202001.md) · tier 1 · report · 2001
- [Report Regarding the Causes of the April 20, 2010 Macondo Well Blowout](../sources/AI%20security%20and%20control/2026-10-19/Macondo%20blowout%20Joint%20Investigation%20report%20-%20BOEMRE%20and%20USCG%202011.md) · tier 1 · report · 2011
- [Reliability of Subsea BOP Systems for Deepwater Application, Phase II DW: Unrestricted version](../sources/AI%20security%20and%20control/2026-10-19/Subsea%20BOP%20reliability%20Phase%20II%20-%20SINTEF%201999.md) · tier 1 · report · 1999
- [Well Control Equipment Systems Safety: 2023 Annual Report](../sources/AI%20security%20and%20control/2026-10-19/Well%20control%20equipment%20failure%20events%202017-2023%20-%20SafeOCS.md) · tier 1 · report · 2023
- [Oil and Gas and Sulfur Operations in the Outer Continental Shelf—Blowout Preventer Systems and Well Control](../sources/AI%20security%20and%20control/2026-10-19/Well%20Control%20Rule%20as%20adopted%20-%20BSEE%202016.md) · tier 1 · legislation · 2016
- [Oil and Gas and Sulfur Operations in the Outer Continental Shelf—Blowout Preventer Systems and Well Control Revisions](../sources/AI%20security%20and%20control/2026-10-19/Well%20Control%20Rule%20revisions%20-%20BSEE%202019.md) · tier 1 · legislation · 2019
- [Oil and Gas and Sulfur Operations in the Outer Continental Shelf—Blowout Preventer Systems and Well Control Revisions](../sources/AI%20security%20and%20control/2026-10-19/Later%20Well%20Control%20Rule%20amendments%20-%20BSEE%202023.md) · tier 3 · legislation · 2023
- [Mini Shear Study](../sources/AI%20security%20and%20control/2026-10-19/Mini%20shear%20study%20-%20WEST%202002.md) · tier 2 · report · 2002
- [Well Control Equipment Systems Safety: 2022 Annual Report](../sources/AI%20security%20and%20control/2026-10-19/On-demand%20detection%20among%20WCE%20failure%20reports%20-%20SafeOCS%202022.md) · tier 2 · report · 2022
- [Shear Ram Capabilities Study](../sources/AI%20security%20and%20control/2026-10-19/Shear%20ram%20capability%20manufacturer%20data%20-%20WEST%202004.md) · tier 2 · report · 2004
