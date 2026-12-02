---
type: source
kind: report
title: "Safety and Security: Amtrak Expects Positive Train Control will be Interoperable with Other Railroads but Could Better Measure System Reliability"
author: ["Amtrak Office of Inspector General"]
issued: 2020-12-11
publisher: "Amtrak Office of Inspector General"
link: "https://amtrakoig.gov/audit-documents/audit-reports/safety-and-security-amtrak-expects-positive-train-control-will-be"
report-number: "OIG-A-2021-004"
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

# Safety and Security: Amtrak Expects Positive Train Control will be Interoperable with Other Railroads but Could Better Measure System Reliability

**Provenance.** Amtrak OIG audit dated December 11, 2020, found through searches for operational PTC failures and false stops. Read methods, reliability findings and initialization/data-entry examples, especially pp. 2, 9-12.

**Who is behind it.** Amtrak's statutory inspector general; signed by Jim Morrison, Assistant Inspector General for Audits. It scrutinizes management and reporting rather than grading a vendor product. Benchmark railroads were selected for reportedly effective practices, not as a representative sample.

## Facts

- OIG states "We did not assess whether the systems slow or stop trains as intended" (p. 2). It audited interoperability through November 30, 2020 and how Amtrak measured on/continuously-operating protection. Original audit scope, not a braking-demand reliability test. ^f1
- For February 2020 NEC dispatcher records, Amtrak counted 18 reliability incidents; OIG "found at least twice as many" in the same documents and additional incidents in other records (pp. 9-10). This establishes undercounting, not a precise final incident total or rate. ^f2
- In February 2020 Amtrak allowed I-ETMS-route trains to depart uninitialized "37 times (less than one percent of train activity on these routes)" (p. 11). Dispatchers could permit departure if addressing initialization would cause more than a ten-minute delay. Historical operating practice; “train activity” has no numeric denominator in the passage. ^f3

## Views

- OIG concludes manual, fragmented reliability reporting leaves both Amtrak and FRA without complete reports and impairs identification of recurring problems (pp. 9-10). It recommends electronic data/reporting tools, interim mitigations and assessment of manual data-entry risk; Amtrak agreed (recommendations/management response). ^v1
- OIG flags oral transfer and manual entry of speed/work-zone restrictions as a human-error pathway despite readbacks and other mitigations (pp. 11-12). This is an identified risk, not a counted failure rate. ^v2

## Summary

The audit separates interoperability completion from the ability to know whether protection remains on throughout operations. Amtrak expected to meet the implementation deadline, but OIG found that its reliability information was fragmented across three systems, manual dispatcher records, employee reports and host-railroad communications. Incomplete records could conceal recurring problems even after installation and interoperability were achieved.

OIG tested the reporting process against February 2020 records, the last normal traffic month before pandemic service reductions. Amtrak staff counted 18 NEC incidents; OIG found at least double that in the same material and more in other records. The result is an ascertainment problem, not an exhaustive event census.

The audit also documents 37 I-ETMS departures without successful initialization that month, under a policy allowing dispatchers to avoid delays exceeding ten minutes. The reported share was under one percent of “train activity,” but the passage does not supply the underlying count or a common cross-system denominator. Other benchmark carriers reported stricter controls, including replacement locomotives or senior approval.

The report does not test braking performance on hazardous demands. Its recommendations concern visibility, mitigation and manual data inputs. Historical forecasts about later enforcement changes should be checked against later laws/rules before being described as current practice.

## Key numbers

- February 2020: 37 I-ETMS departures uninitialized, less than one percent of stated route train activity (p. 11).
- February NEC reliability incidents: staff 18; OIG at least twice that from the same source (p. 9).

## Methods and limits

Audit April-November 2020, internal records, interviews and four selected benchmark carriers. Initialization events, reliability-report omissions and braking effectiveness are distinct outcomes.
