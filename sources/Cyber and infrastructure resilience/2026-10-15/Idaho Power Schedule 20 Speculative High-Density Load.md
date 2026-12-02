---
type: "source"
kind: "standard"
title: "Idaho Power Schedule 20: Speculative High-Density Load"
author: ["Idaho Power Company"]
issued: "2025-12-30"
publisher: "Idaho Power / Idaho Public Utilities Commission"
link: "https://docs.idahopower.com/pdfs/AboutUs/RatesRegulatory/Tariffs/20.pdf"
accessed: "2026-10-15"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Idaho Power Schedule 20: Speculative High-Density Load

**Provenance.** Current eight-sheet tariff PDF, all sheets read. Composite edition: original load-control sheets effective January 1, 2024, with revised rates and definitions approved December 30, 2025 and effective January 1, 2026. Found while comparing utility tariffs rather than assuming Texas is unique.

**Who is behind it.** Idaho Power's commission-approved tariff defines enforceable service terms. The utility controls events and benefits from predictable interruptibility; no separate evidence of operational performance is contained in the tariff.

## Facts

- The utility may call events "to remotely disconnect electric service" at its discretion (sheet 20-5). It specifies June 15–September 15, weekdays excluding holidays, 1–11 p.m., maximum 10 hours/event and 225 hours/year. As of retrieved tariff, October 15, 2026; original tariff. ^f1
- Customers receive "not less than two (2) hours" notice, normally by phone or mutually agreed method (sheet 20-5). The event window is notice before planned interruption, not the physical switch's actuation time. As of edition; original. ^f2
- Interconnection facilities include "reclosers, load control devices" enabling interruption at the delivery point (sheet 20-2). As of edition; original prescribed equipment examples, not installed-unit inventory. ^f3
- Loads "exceeds 20,000 kW" require special contracts rather than Schedule 20 (sheet 20-2). Applicability targets rapidly relocatable speculative loads meeting at least four listed characteristics, not all data centers. As of edition; original. ^f4
- Event restrictions "do not apply" during company-requested emergency reductions or events beyond its control (sheet 20-5). As of edition; original exception, not an unlimited ordinary-event entitlement. ^f5

## Views

- No separate empirical assessment. The tariff's design treats qualifying speculative load as interruptible and makes remote-capable facilities part of the interconnection arrangement. ^v1

## Summary

Idaho Power provides a clear example of an existing utility tariff expressly authorizing remote disconnection of a defined computing-oriented load class. The right belongs to the utility, which chooses events and notifies customers in advance. The tariff names the electrical equipment used to enable interruption at the point of delivery rather than relying solely on a customer promise to turn down consumption.

The regular interruption window is tightly specified. Events occur during a summer weekday period, with at least two hours' notice, a maximum duration per event and an annual hours limit. Those restrictions are separate from system-emergency or uncontrolled interruptions. They should not be treated as advance-notice guarantees during every emergency, and the two-hour warning supplies no measured command or breaker response time.

Applicability is equally important. Schedule 20 concerns loads able to relocate quickly in response to short-term economic signals and displaying a specified cluster of speculative-load characteristics. A customer's requirement above 20 MW instead requires a special contract. The schedule therefore establishes a real legal and equipment precedent, particularly relevant to cryptocurrency-style loads, without establishing the terms for a gigawatt hyperscale AI facility. Larger contracts need their own reading.

The document does not report event counts, compliance, false-trip experience, test results or cybersecurity. It also permits separately metered building-support circuits by arrangement, so interruption of the commercial load should not automatically be equated with loss of every service at the premises. Actual event and control-system evidence remains needed before assigning reliability or enforcement performance.

## Key numbers

- ≤20 MW schedule scope; larger requires special contract (20-2, f4).
- ≥2-hour notice; 10 hours/event; 225 hours/year; June 15–September 15, weekdays 1–11 p.m. (20-5, f1/f2).

## Methods and limits

All eight tariff sheets read; current compiled PDF includes different effective dates. No event log, commissioning test or security design was found. The 20 MW scope limit prevents transferring these terms to larger facilities without reviewing their contracts.
