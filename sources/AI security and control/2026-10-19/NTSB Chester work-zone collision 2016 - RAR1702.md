---
type: source
kind: report
title: "Amtrak Train Collision with Maintenance-of-Way Equipment, Chester, Pennsylvania, April 3, 2016"
author: ["National Transportation Safety Board"]
issued: 2017-11-14
publisher: "National Transportation Safety Board"
link: "https://www.ntsb.gov/investigations/AccidentReports/Reports/RAR1702.pdf"
report-number: "NTSB/RAR-17/02; PB2018-100263"
accessed: 2026-10-19
tier: 1
areas: ["AI security and control"]
topics: ["Positive train control implementation and operating reliability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Amtrak Train Collision with Maintenance-of-Way Equipment, Chester, Pennsylvania, April 3, 2016

**Provenance.** NTSB final investigation, found while searching accidents occurring despite PTC. Read title/abstract, work-zone protection analysis pp. 49-50 and conclusions/probable cause. It supplies a different mechanism from Philadelphia and DuPont.

**Who is behind it.** Independent federal accident investigator. Findings concern dispatcher/foreman communications, missing physical protection and Amtrak practices. NTSB's description supports a precise distinction between a technical malfunction and correct execution of unsafe human-supplied state.

## Facts

- On April 3, 2016 train 89 struck maintenance equipment on active track near Chester; "Two roadway workers were killed, and 39 other people were injured" (Abstract). Original investigation. ^f1
- "The PTC system functioned as designed" but preceding human activities rendered it useless for preventing this work-area incursion (p. 49, section 3.5). PTC had been installed on the territory. This is a documented operational protection failure, not evidence of a broken braking actuator. ^f2
- The night foreman released foul time at 7:29 a.m.; "the dispatcher removed the electronic block at 7:31 a.m." (p. 49). The crew/equipment remained on track. Original reconstruction of two separate actions and times. ^f3
- Supplemental shunting devices make track appear occupied and provide redundant signal protection even after electronic blocks are removed; "the work crew did not use SSDs" (p. 49). The dispatcher did not challenge their absence. Original accident-specific finding. ^f4

## Views

- NTSB concludes "had the foremen ensured SSDs were in place, the accident would not have occurred" (p. 50). It recommends independent equipment-location information for dispatchers and dispatch systems, rather than relying wholly on the same communications chain. ^v1
- The probable-cause account includes failed protection transfer between foremen and a policy requiring SSDs without ensuring the foreman had them available (p. 68). This is an organizational/control-state failure, not a deliberate engineer cutout. ^v2

## Summary

Chester is a useful limit case for a mandated automatic stop because the protection was installed and operated according to its design. The train-control system depended on the dispatcher-entered work-zone state. When the outgoing foreman released foul time and the dispatcher removed the electronic block, the system no longer treated the relevant track as protected, although workers and equipment remained there.

A separate physical safeguard could have supplied independent occupancy information. Supplemental shunting devices should have caused the signaling system to treat the track as occupied, preserving a protection layer even after removal of the electronic block. The investigation found these devices were not used. NTSB concludes their presence would have prevented the collision.

The case therefore documents loss of protective meaning through human authorization/state changes and missing redundant inputs. It should not be reduced to “PTC failed” without the mechanism, nor described as the engineer arbitrarily overriding an active braking command. The train was authorized to proceed under the state presented to the system.

NTSB's recommendations include more reliable protection transfer and independent location information for maintenance equipment. These are accident-derived proposals, not measured post-change effectiveness results. The report supplies causal reconstruction for one collision, not a frequency of work-zone input errors across the railroad system.

## Key numbers

- Foul time released 7:29 a.m.; electronic block removed 7:31 a.m. (p. 49).
- Two workers killed; 39 other people injured (Abstract).

## Methods and limits

Single-accident reconstruction. “Functioned as designed” refers to the installed PTC system in this event; it is not a general reliability endorsement.
