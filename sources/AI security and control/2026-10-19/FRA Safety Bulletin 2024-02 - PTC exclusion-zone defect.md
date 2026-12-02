---
type: source
kind: report
title: "Safety Bulletin 2024-02: Positive Train Control Error and Malfunction – Train May Not be Protected"
author: ["Federal Railroad Administration, Office of Railroad Safety"]
issued: 2024-02-13
publisher: "Federal Railroad Administration"
link: "https://railroads.dot.gov/elibrary/safety-bulletin-2024-02-positive-train-control-error-and-malfunction-train-may-not-be"
report-number: "Safety Bulletin 2024-02"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Positive train control implementation and operating reliability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Safety Bulletin 2024-02: Positive Train Control Error and Malfunction – Train May Not be Protected

**Provenance.** One-page FRA safety bulletin, read in full from the original PDF. Found through PTC failure searches. Issue date comes from the bulletin; the catalogue's later update date is not issuance.

**Who is behind it.** FRA Office of Railroad Safety relays an updated supplier/software-failure notification and short-term mitigations. The bulletin calls itself informal. Its low-risk assessment depends on a specific combination of circumstances; it is not a fleet-wide reliability test.

## Facts

- FRA received the updated failure notification February 6, 2024 and issued the bulletin February 13, 2024 (PDF p. 1). Receipt and issuance are separate events. Original regulatory notice. ^f1
- The I-ETMS onboard defect "may cause a speed restriction within a zone not to be enforced" (PDF p. 1). FRA specifies that it was "found during lab testing and has not yet occurred in the railroad operating environment" (same page). A documented defect, not a demonstrated operational crash or rate. ^f2
- Pending a software fix, the supplier recommends avoiding manual direction changes over/adjacent to a switch; if necessary, "cut out the PTC system and re-initialize it with the correct timetable direction" (PDF p. 1). This is an authorized restoration procedure, not evidence that arbitrary disabling is permitted. ^f3

## Views

- FRA considers the risk low at that time because a unique series of circumstances is required; it asks railroads to brief employees/contractors on supplier mitigations (PDF p. 1). The assessment is dated February 2024 and does not establish later fix completion. ^v1

## Summary

This bulletin documents a software defect capable of suppressing speed-restriction enforcement even though PTC is deployed. The problematic interaction involves direction selection near a switch and an exclusion zone. It is relevant to automatic-stop assurance because an active system's interpretation of location or direction can affect which protections apply.

The key evidentiary qualifier is that FRA says the defect was found in laboratory testing and had not occurred in railroad operations. The bulletin should therefore not be treated as an observed crash cause, a failed operational braking demand or a basis for calculating a failure rate.

The short-term response combines human procedures and system reinitialization. Crews should avoid the triggering manual direction change; if they need it, they should cut out and initialize with the correct timetable direction so the onboard system reacquires switch state and removes the exclusion zone. A gray display indicates that zone. Specific software-version ranges are listed in the original bulletin.

FRA describes the notice as informal and its risk judgment as low given the required circumstances. This source does not show when every railroad applied a permanent update or whether the mitigation was followed in practice.

## Key numbers

- Updated notification February 6, 2024; bulletin February 13, 2024 (PDF p. 1).
- No exposure denominator or observed operational-event count is supplied.

## Methods and limits

Single-page notification/mitigation bulletin based on reported software defect. No independent test dataset or later closure record.
