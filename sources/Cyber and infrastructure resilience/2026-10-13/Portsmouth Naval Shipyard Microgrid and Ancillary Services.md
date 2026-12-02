---
type: source
kind: report
title: "Portsmouth Naval Shipyard Microgrid and Ancillary Services – Kittery, ME"
author: ["Colonnese, Anthony","Ameresco, Inc."]
issued: 2017
publisher: "Environmental Security Technology Certification Program"
link: "https://serdp-estcp.mil/projects/details/46863445-be59-49b0-9a7e-0aa30f31f5b8"
report-number: "EW-201350"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Planned islanding and microgrid resilience"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
full-text-checked: 2026-10-13
---

# Portsmouth Naval Shipyard Microgrid and Ancillary Services – Kittery, ME

**Provenance.** Read the [August 2017 Cost & Performance Report](https://s3.us-gov-west-1.amazonaws.com/sepub-demo-0001-124733793621-us-gov-west-1/s3fs-public/project_documents%2FEW-201350%2BCost%2B%2526%2BPerformance%2BReport.pdf), especially §§2.2, 6, 8. Separate longer Final Report not read.

**Who is behind it.** Ameresco-led DoD contractor demonstration; principal investigator Colonnese. Implementer evaluates its own system; public-release statement on cover.

## Facts

- Original demonstration, reported 2017: two of three actual utility-loss events caused "blackout of the Shipyard" (§8, p.50); tie protection was too slow (§2.2, p.10). ^f1
- Verification tests completed islanding/load shedding in 32–40 ms after detection; total "a maximum of 72 ms" (§6, p.35). Original measurements, 2017. ^f2

- In 2017 verification, battery dispatch reached 500 kW in approximately "416 ms", but bridge-load accounting remained unsuccessful (§6, p.36). Original test. ^f3

## Views

- Project recommends utility remote transfer trip to improve fault isolation (§2.2). No confidence interval. ^v1

## Summary

Fast load shedding passed tests but could not reliably outrun real faults. Islanding depends on coordinated protection, beyond installing local generation.

## Key numbers

Timings and battery response above; results do not measure attacker resistance.

## Methods and limits

Controlled tests plus field events; no hostile-controller test. Table 3-1 (p.14) instead counts four live events with one success: unresolved denominator inconsistency; do not infer a reliability rate.
