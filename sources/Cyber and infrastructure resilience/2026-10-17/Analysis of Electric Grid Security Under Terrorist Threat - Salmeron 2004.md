---
type: "source"
kind: "paper"
title: "Analysis of Electric Grid Security Under Terrorist Threat"
author: ["Salmeron, Javier","Wood, Kevin","Baldick, Ross"]
issued: "2004-05"
publisher: "IEEE Transactions on Power Systems"
link: "https://doi.org/10.1109/TPWRS.2004.825888"
doi: "10.1109/tpwrs.2004.825888"
license: "NPS archive identifies this as a U.S. Government work without U.S. copyright protection; DOI metadata also lists the IEEE license URL"
tier: 1
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Analysis of Electric Grid Security Under Terrorist Threat

**Provenance.** Peer-reviewed paper, read in the Naval Postgraduate School [Calhoun archived edition](https://hdl.handle.net/10945/36729), including results, assumptions and conclusions. Found from the assigned foundational citation. DOI helper verified the work; author names expanded from its byline. The helper also printed an unverified open-access URL; the NPS archived edition was used instead.

**Who is behind it.** Salmeron and Wood were operations researchers at NPS; Baldick was an electrical engineering professor at UT Austin. Funding: DOJ Office of Justice Programs/Office of Domestic Preparedness, Office of Naval Research and Air Force Office of Scientific Research (p.905). Defensive optimization research with illustrative adversary and repair assumptions, rather than observed attack outcomes.

## Facts

- **Networks and count unit.** The experiments use one- and two-area IEEE RTS-96 networks: "general reference grids" (p.909), with 2,850 and 5,700 MW total load (Figs.1–2). M denotes a weighted attack-resource budget, not the number of failed substations. Lines, transformer units, buses and entire substations are distinct objects (§II.C, §III.B). Original model/results, as of 2004. ^f1
- **Initial loss examples.** At M=6, two one-area examples shed 1,258 and 1,373 MW (44.1% and 48.2%); at M=12 a two-area example sheds 2,516 MW (44.1%). The text cautions that these observations "do not necessarily generalize" (p.910, §III.C). These are mixed-component examples, not six- or twelve-site national blackout thresholds. Original results, as of 2004. ^f2
- **Repair-time inputs.** "Outage duration for transformers is 768 hours" (p.910, §III.D). The same section and Table I assign 72 hours to overhead lines, 360 to buses and 768 to whole substations; these are assumed repair/replacement times, loosely based on RTS data, with longer line repair allowed for intentional damage and limited crews. Original assumptions, as of 2004; Table I visually checked. ^f3
- **Persistence differs from initial magnitude.** Table II's energy-maximizing example sheds 902 MW during hours 0–72 and 708 MW during hours 72–768, totaling 557,712 MWh. The peak-maximizing comparison sheds 1,373 MW only during hours 0–72, totaling 98,856 MWh. Figure 5 confirms "Total energy shed is 557 712 MWh" (p.911). Original results, as of 2004; Table II row/column alignment visually checked. ^f4
- **Excluded early dynamics.** "cascading outages immediately after attack are ignored" (p.906, §II.A). The DC optimal-power-flow model evaluates service after initial restoration of undamaged equipment; it neglects reactive power and nonlinear losses. SCADA hardening is assumed (p.905). Original modeling scope, as of 2004. ^f5

## Views

- The authors recommend considering repair duration when choosing assets to harden: a larger initial loss can be less disruptive over time than damage to slow-to-replace equipment (§III.D–E). They describe their algorithm as heuristic and leave detailed restoration, uncertainty, voltage collapse and angular instability for future research (§IV). No probability or confidence interval for real attacks is given. ^v1

## Summary

This paper supplies an explicit bridge between component interdiction and prolonged service loss. A bilevel model selects a resource-constrained disruption while an idealized grid operator redispatches generation and sheds load to minimize operating and outage cost. A time-phased extension repeats DC optimal power flow as assumed repairs restore components. Demand is held constant over time.

The experiments concern small reliability benchmarks, not geographically distant sites in a national model. At the same M=6 budget, maximizing instantaneous load loss yields a much smaller cumulative loss than maximizing unserved energy: 98,856 versus 557,712 MWh (Table II). The latter result persists to the assumed 768-hour repair endpoint. The source therefore establishes sensitivity of criticality rankings to the objective and repair inputs; it does not establish that a particular count of real substations causes a national month-long blackout.

## Key numbers

- 2,850/5,700 MW benchmark demand: Figs.1–2, p.909; Facts f1.
- 72/360/768 hours assumed repair times: §III.D, pp.910–911; Facts f3.
- 557,712 versus 98,856 MWh cumulative loss: Table II, p.911; Facts f4.

## Methods and limits

DC approximation, heuristic search, simplified resource accounting, fixed repair durations and an idealized post-event operator response. It neither simulates the initiating cascade nor demonstrates blackstart or logistical restoration. Geographical separation of attacks is not a reported experimental variable. The result counts are not interchangeable with whole sites.
