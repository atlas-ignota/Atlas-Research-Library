---
type: "source"
kind: "report"
title: "Information Request EA24002-01 — Honda Collision Mitigation Braking System"
author: ["National Highway Traffic Safety Administration"]
issued: "2024-07-18"
publisher: "NHTSA Office of Defects Investigation"
link: "https://static.nhtsa.gov/odi/inv/2024/INIM-EA24002-15149.pdf"
report-number: "EA24002-01; INIM-EA24002-15149"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Automatic emergency braking effectiveness and false activation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Information Request EA24002-01 — Honda Collision Mitigation Braking System

**Provenance.** Original ODI letter to Honda, found through EA 24-002 and read selectively: scope/definitions and technical requests, especially Request 13. It accompanies [[NHTSA EA24002 - Honda AEB engineering analysis opening 2024]].

**Who is behind it.** NHTSA exercising information-gathering powers over a manufacturer under investigation. A demand for records establishes what investigators sought, not that the manufacturer supplied it or that the requested performance was achieved.

## Facts

- Dated "July 18, 2024", the letter reports "1,397 reports of inadvertent activation of CMBS" without an imminent collision hazard (p. 1). Scope is 2017–2022 CR-V and 2018–2022 Accord equipped with CMBS. Original July 2024 complaint snapshot, distinct from April EA opening counts. ^f1
- It defines the alleged defect as "CMBS engages automatic emergency braking (AEB) with no imminent collision hazard present" (p. 1). This is the inquiry's allegation definition, not its final conclusion. ^f2
- Request 13(a) seeks design requirements including "false positive rate, receiver operating characteristic curve, etc." (printed p. 8). As of July 2024; original requested technical evidence, not a published ROC curve or false-positive estimate. ^f3
- Request 13 also seeks stored braking-event data, responses to false tracks, stage-entry/exit logic, thresholds, minimum/maximum deceleration and braking durations, and all driver overrides (p. 8). It specifically asks whether accelerator override requires first "fully release the pedal" (Request 13(j)(i), p. 8). Original evidence demand about detection-to-actuation and recovery. ^f4

## Views

- ODI's structure treats false-target handling, event records, thresholds, brake dynamics and override conditions as relevant to investigating the allegation (Request 13, p. 8). That relevance is an inference from the requested items; no empirical result is reported. ^v1

## Summary

The letter moves beyond complaint totals to the technical evidence needed to assess false braking. It identifies 1,397 reports as of July 18, 2024 and defines the alleged defect as CMBS applying emergency braking without an imminent collision hazard.

Request 13 is particularly useful: investigators seek false-positive requirements and ROC information, braking-event storage, management of false target tracks, warning and intervention thresholds, deceleration magnitude and ramp, duration, brake holding at standstill, sensor-misalignment behavior and RF interference. They also ask for all override inputs, minimum thresholds/durations and whether an accelerator override requires release before reapplication.

These requests would support analysis of both inappropriate activation and the severity/controllability of the resulting stop. The public letter does not contain Honda's answers, raw event data, a measured error rate, or proof that any particular safeguard worked. It therefore belongs as an investigative-method source alongside, rather than as a substitute for, eventual findings.

## Key numbers

1,397 reports as of July 18, 2024 (p. 1; f1). No disclosed false-positive rate or ROC value (f3).

## Methods and limits

Original information request, selectively read technical sections. The underlying manufacturer response and individual complaints were not reviewed. A request's list of desired variables must not be converted into evidence of an implemented or effective control.
