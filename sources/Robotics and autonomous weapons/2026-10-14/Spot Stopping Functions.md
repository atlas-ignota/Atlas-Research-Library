---
type: source
kind: webpage
title: "Spot Stopping Functions"
author: ["Boston Dynamics"]
publisher: "Boston Dynamics Support Center"
link: "https://support.bostondynamics.com/s/article/spot-stopping-functions"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link","Humanoid robot functional safety and certification","Runtime failure detection and recovery for robot policies"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Spot Stopping Functions

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 4 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read indexed documentation on operational, safety-related and emergency stops. Live support rendering failed; revision unverified.

## Who is behind it

Manufacturer product safety documentation; exact current revision not exposed by indexed retrieval.

Draft’s assessment: Manufacturer safety documentation, specifying functions and limitations. Not field reliability evidence; model/configuration applicability matters.

## Facts

- Operational stopping on stairs may first “exit the staircase”, depending on settings. Operational-stop warning. Loss of communication need not mean immediate immobility. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Safety-related stopping de-energizes motors; on slopes or stairs Spot “may tip over”. Safety-related-stop warning. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- The specified maximum response time is “200 ms”, and flat-ground stopping distance one metre. Safety-related stop and Stopping distance; different quantities. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- Emergency stopping is “NOT a primary protective measure”; restart requires deliberate reset and restart. Emergency Stop section. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Manufacturer guidance requires visibility for emergency stopping because forced loss of stability can create additional hazards. Treat this as operating guidance tied to the product, not a general emergency procedure for robots. ^v1

Analyst: do not equate stop-command receipt, motor-power removal, cessation of motion and arrival at a safe posture. This source supports that distinction but supplies no observed field miss-rate or false-alarm denominator. ^v2

## Summary

Boston Dynamics distinguishes operational stopping, motor-de-energizing safety stops and manually triggered emergency stops. The documented functions can produce different physical outcomes: an operational stop on stairs may first complete stair exit, while de-energization can remove balance and cause tipping. Maximum signal response time and stopping distance measure separate stages. An emergency stop requires deliberate reset and restart and is a secondary protective function. Applicability depends on model and configuration, and some payload-port configurations disable the safety stop. This supports evaluating safe posture and residual motion alongside intervention commands. The page provides specifications and warnings rather than observed deployment error rates or a universal robot emergency procedure.

## Key numbers

- 200ms maximum response;1metre flat-ground stopping distance (Safety-related stop/Stopping distance).

## Methods and limits

- Direct support rendering failed; indexed primary text read, revision/date unknown.

## Source check — 2026-10-14

- f1: verified (Operational stop: Warning). May move up/down staircase before operational stop, depending settings; indexed primary. [Primary passage](https://support.bostondynamics.com/s/article/spot-stopping-functions).
- f2: verified (Safety-related stop: Warning). Quote and surrounding claim hold in primary text. [Primary passage](https://support.bostondynamics.com/s/article/spot-stopping-functions).
- f3: verified (Safety-related stop: Warning). Response time200ms; flat-ground maximum stopping distance1metre in distinct section. [Primary passage](https://support.bostondynamics.com/s/article/spot-stopping-functions).
- f4: verified (Emergency Stop). Quote and surrounding claim hold in primary text. [Primary passage](https://support.bostondynamics.com/s/article/spot-stopping-functions).

## Versions and access routes

- [Source edition / access route](https://support.bostondynamics.com/s/article/spot-stopping-functions).
