---
type: "source"
kind: "report"
title: "The FDIC’s Incident Detection and Response Program"
author: ["Federal Deposit Insurance Corporation, Office of Inspector General"]
issued: "2026-08-31"
publisher: "Federal Deposit Insurance Corporation, Office of Inspector General"
link: "https://www.fdicoig.gov/reports-publications/audits-and-evaluations/fdics-incident-detection-and-response-program"
report-number: "AUD-26-03"
accessed: "2026-10-20"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Compute-facility security audits and remediation evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The FDIC’s Incident Detection and Response Program

**Provenance.** Imported from the October 20 Escher dot draft; checked the official public redacted report AUD-26-03 and its official publication record. The record dates publication to 2026-08-31. Read the findings, scope and methods, and Appendix 2; did not reconstruct redactions.

**Edition read.** [Source text](https://www.fdicoig.gov/sites/default/files/reports/2026-09/The%20FDICs%20Incident%20Detection%20and%20Response%20Program%20-%20Redacted%20Final%20Report%20-%20Redacted.pdf).

**Who is behind it.** FDIC's Office of Inspector General conducts institutional oversight and directly tested scoped detection using production laptops. It used government auditing standards. The report excludes an assessment of the managed-service and professional-services contractors (p. 20), so its findings should not be presented as contractor performance scores.

## Facts

- September 2025 testing found no SIEM notable event from the assessed endpoint logs for 45 of 50 emulations: "45 (90 percent) of our 50 adversarial emulated tests" (pp. 7–8; Appendix 2, p. 24). This is a scoped detection denominator. Local administrator access and disabled protection supported assumed-breach testing; other tools sometimes generated events (p. 8 n. 17; p. 24). As of the August 2026 report; original OIG tests. ^f1

- Rules of engagement stipulated that "testing endpoints should not be isolated" (p. 17). Responders instead documented the containment, eradication and recovery steps that would be performed (p. 18). As of September 2025 testing, reported August 2026; original methods, not observed execution of those response steps. ^f2

- The FDIC lacked a complete evidential trail for incident-response testing and follow-through: "IRP testing results could not be provided to the OIG" (p. 14). The recovery plan was last updated in June 2018, and OIG found testing processes did not cover the entire lifecycle (pp. 14–15). As of the report's fieldwork; original document review, not a claim that no response capability existed. ^f3

## Views

- FDIC OIG recommends closing detection coverage gaps, reviewing endpoint permissions, improving separation-related access removal, and coordinating lifecycle testing and plan updates. It also reports effective controls in eight areas (p. 7); its assessment is mixed, not a whole-system failure probability. ^v1

## Summary

The audit tests a particular telemetry-to-SIEM detection path under assumed-breach conditions. Its 45/50 result (pp. 7–8, 24) therefore concerns notable events from specified endpoint logs, rather than overall attack success or all defensive sensors. The auditors deliberately avoided endpoint isolation to continue the exercise, and response personnel recorded planned containment and recovery instead of carrying those operations out (pp. 17–18). This makes the report especially useful for separating telemetry, detection, response documentation and exercised recovery. A separate documentary finding concerned unavailable incident-response test results and incomplete updating of related recovery plans. OIG nevertheless found effective controls in eight security areas. The read edition establishes a scoped historical control gap and recommendations; it does not demonstrate completed remediation or a later successful retest. The exercise permissions are therefore central to interpreting the result. Deliberately continuing tests after a detected event changes what can be learned about interruption and recovery. Likewise, the absence of test documentation establishes an assurance gap without proving that the underlying team could never respond. The report separates these limitations from its positive findings instead of assigning one aggregate security score.

## Key numbers

- 45 of 50 emulations, or 90%, lacked notable events in the scoped SIEM/EDR path (pp. 7–8, 24); September 2025 tests.

## Methods and limits

Redacted public report; underlying logs, scanned management-response details and later retests were not independently inspected. No emulation procedures are reproduced. Detection testing deliberately bypassed or disabled some protections and did not measure end-to-end recovery.
