---
type: "source"
kind: "report"
title: "Standard Technical Specifications — Westinghouse Plants: Specifications (NUREG-1431, Revision 5, Volume 1)"
author: ["U.S. Nuclear Regulatory Commission"]
issued: "2021"
publisher: "U.S. Nuclear Regulatory Commission, Office of Nuclear Reactor Regulation"
link: "https://www.nrc.gov/docs/ML2125/ML21259A155.pdf"
report-number: "NUREG-1431, Revision 5, Volume 1; ML21259A155"
accessed: "2026-10-19"
license: "US government work"
tier: 1
areas: ["AI security and control"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Standard Technical Specifications — Westinghouse Plants: Specifications (NUREG-1431, Revision 5, Volume 1)

**Provenance.** Official September 2021 model specifications, found through NRC's current-versions index. Read §1.3 and selected §3.3.1 actions, not every system in the volume. Action/condition/time columns on pp.3.3.1-4 and -8 were visually checked against rendered PDF pages. NRC's index also offers post-Revision-5 travelers; this note fixes the baseline edition.

**Who is behind it.** NRC staff model specifications developed with licensees and reactor owners groups. These become enforceable through a plant's approved licence specifications; the model is not identical to every operating plant's licence. Brackets and reviewer notes identify options needing plant-specific selection.

## Facts

- Completion time is time to finish a required action; by default it starts when the responsible senior licensed operator "makes the determination that an LCO is not met" and the action condition is entered (§1.3, p.1.3-1). Exceptions can specify another clock. Original model convention, September 2021. ^f1
- For one inoperable channel under condition E, E.1 says "Place channel in trip" within 72 hours, or the bracketed risk-informed-program alternative. A bracketed note permits bypass for up to 12 hours for surveillance of other channels; a reviewer option addresses installed bypass-test capability (§3.3.1, p.3.3.1-4). Original model action; table visually verified. ^f2
- For one turbine-trip channel, R.1 specifies "Place channel in trip" in 72 hours, with the same bracketed risk-informed alternative and 12-hour surveillance-bypass note. If condition R's required action/time is not met, S.1 requires power below the plant-specific [P-9] setpoint in "4 hours" (p.3.3.1-8). Original model; R/S rows visually verified. ^f3
- A source-range neutron-flux channel has a 48-hour restore action under J, with a risk-informed alternative; missed C/J actions require rod insertion "Immediately" and prevention of rod withdrawal within "1 hour" under K (p.3.3.1-6). Original model, September 2021. ^f4

## Views

- NRC encourages licence upgrades consistent with improved STS, while emphasizing adoption of related requirements together (publication abstract). Recommendation toward consistent specifications, not evidence that all licences use these exact clocks. ^v1

## Summary

The model ties each deficient condition to specified actions, time limits and applicability. A channel may need restoration, placement in a protective trip state, or a change in operating power. A temporary surveillance bypass is separately bounded. These are different operations: a 72-hour action to place a channel in trip is not a generic 72-hour authorization to remove all reactor protection.

The clock convention is explicit, and exceptions can modify its trigger. Multiple conditions have separately tracked obligations. Some model alternatives refer to a risk-informed completion-time programme; bracketed material and setpoints need plant-specific treatment. To establish an actual plant's permission, read the adopted technical specifications and amendments rather than transporting a model row wholesale.

## Key numbers

- E/R: 72 hours to trip, optional 12-hour surveillance bypass; S: 4 hours to reduce power after missed R action (pp.3.3.1-4, -8).
- J: 48 hours to restore; K: immediate rod-insertion action and 1 hour to prevent withdrawal (p.3.3.1-6).

## Methods and limits

Model requirements, not actual outage measurements. Selected action tables were read and two key pages rendered. Bracketed alternatives remain visible in the saved full text; no particular licence's risk-informed programme was reviewed.
