---
type: topic
title: "Grid interdiction models and physical-attack estimates"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Grid interdiction models and physical-attack estimates

**Scope.** Published physical-attack scenarios, line/substation interdiction models and reported unpublished national vulnerability estimates. [[Critical grid asset selection and restoration targets]] covers operational targets and asset selection; [[Large power transformer spares and supply]] covers inventory/production evidence.

**Read this first.** This organizes existing library reading notes; their edition, reading and attribution limits apply. This pass does not newly verify the primary publications.

## Overview

- **No common national critical-site count follows from these sources.** CRS says FERC's method/results were unpublished; Bienstock and Verma count removed lines in modified test networks. [CRS f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Physical%20Security%20of%20the%20US%20Power%20Grid%20-%20CRS%20R43604%202015.md) [Bienstock/Verma f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/The%20N-k%20Problem%20in%20Power%20Grids%20-%20Bienstock%20and%20Verma%202010.md)
- **Restoration duration is often an input or qualitative judgment.** Salmeron's 2009 repair times are illustrative; NRC's long-duration warning is an expert assessment. [Salmeron et al. f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Worst-Case%20Interdiction%20Analysis%20of%20Large-Scale%20Electric%20Power%20Grids%20-%202009.md) [NRC v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Terrorism%20and%20the%20Electric%20Power%20Delivery%20System%20-%20NRC%202012.md)
- **Models distinguish initial peak loss from accumulated unserved energy.** Optimizing recovery spares changes cumulative energy in one regional scenario, without modeling initial cascades. [Salmeron/Wood f4–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/The%20Value%20of%20Recovery%20Transformers%20Against%20Attack%20-%20Salmeron%20and%20Wood%202015.md)

## Facts

- CRS' July 2015 report says neither FERC ESL methodology nor results were publicly released. Its thirty-critical/nine-loss account repeats Rebecca Smith's reporting and records an official dispute over assumptions. [CRS f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Physical%20Security%20of%20the%20US%20Power%20Grid%20-%20CRS%20R43604%202015.md)
- OTA's 1990 six-area assessment uses postulated attacks at about 80% peak load with about 20% generation unavailable. Some two/three-site cases restore most customers within thirty minutes, others require weeks of rolling outages; its dispersed eight-site example describes months of degraded operation. [OTA f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Physical%20Vulnerability%20of%20Electric%20Systems%20-%20OTA%201990.md)
- NRC's public report was completed in fall 2007 before 2012 release. Its months-to-years restoration warning is an expert assessment without a published numeric-site simulation or recovery curve. [NRC f1–f3, v1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Terrorism%20and%20the%20Electric%20Power%20Delivery%20System%20-%20NRC%202012.md)
- Bienstock and Verma's N–k experiments remove lines and test throughput thresholds in capacity-modified benchmark networks. Their static models supply neither a national substation threshold nor a restoration clock. [Bienstock/Verma f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/The%20N-k%20Problem%20in%20Power%20Grids%20-%20Bienstock%20and%20Verma%202010.md)
- Salmeron and Wood's recovery-transformer model assumes eligible replacement in 240 hours with a spare versus 720 without. For five modeled substation losses, unserved energy falls from 873.5 GWh with no spares to 514.6 GWh with four optimally selected spares; these are model-specific inputs/results. [Salmeron/Wood f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/The%20Value%20of%20Recovery%20Transformers%20Against%20Attack%20-%20Salmeron%20and%20Wood%202015.md)
- Smith's March 2014 article reports nine transmission-substation losses across three grids in an unpublished FERC analysis. A separate eighteen-month memo claim adds a transformer manufacturer; it is not the nine-site-only result. [Smith f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/US%20Risks%20National%20Blackout%20From%20Small-Scale%20Attack%20-%20WSJ%202014.md)
- Salmeron, Wood and Baldick infer >500 substation groupings from a regional network that omits substation information. Their five-site energy-maximizing case yields 1,095 GWh unserved under illustrative repair times; initial cascading is outside the post-restoration model. [Salmeron et al. f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Worst-Case%20Interdiction%20Analysis%20of%20Large-Scale%20Electric%20Power%20Grids%20-%202009.md)

## Views

## Contradictions

## Key numbers

Numbers remain attached to their dated source and population above.

## Open questions

No dedicated existing Q-note was identified in this organizing pass.

## Gaps

No validated current national network, public FERC replication package or observed coordinated-attack restoration distribution is supplied. Physical sites, inferred groups, branches, MW and GWh remain distinct.

## Sources
- [Physical Security of the U.S. Power Grid: High-Voltage Transformer Substations](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Physical%20Security%20of%20the%20US%20Power%20Grid%20-%20CRS%20R43604%202015.md) · tier 1 · report · 2015
- [Physical Vulnerability of Electric Systems to Natural Disasters and Sabotage](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Physical%20Vulnerability%20of%20Electric%20Systems%20-%20OTA%201990.md) · tier 1 · report · 1990
- [The Value of Recovery Transformers in Protecting an Electric Transmission Grid Against Attack](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/The%20Value%20of%20Recovery%20Transformers%20Against%20Attack%20-%20Salmeron%20and%20Wood%202015.md) · tier 1 · paper · 2015
- [Worst-Case Interdiction Analysis of Large-Scale Electric Power Grids](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Worst-Case%20Interdiction%20Analysis%20of%20Large-Scale%20Electric%20Power%20Grids%20-%202009.md) · tier 1 · paper · 2009
- [Terrorism and the Electric Power Delivery System](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/Terrorism%20and%20the%20Electric%20Power%20Delivery%20System%20-%20NRC%202012.md) · tier 2 · report · 2012
- [The $N-k$ Problem in Power Grids: New Models, Formulations, and Numerical Experiments](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/The%20N-k%20Problem%20in%20Power%20Grids%20-%20Bienstock%20and%20Verma%202010.md) · tier 2 · paper · 2010
- [U.S. Risks National Blackout From Small-Scale Attack](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-17/US%20Risks%20National%20Blackout%20From%20Small-Scale%20Attack%20-%20WSJ%202014.md) · tier 2 · article · 2014
