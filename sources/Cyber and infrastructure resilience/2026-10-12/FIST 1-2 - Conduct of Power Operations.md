---
type: "source"
accessed: 2026-10-12
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies","Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Facilities Instructions, Standards, and Techniques Volume 1-2: Conduct of Power Operations"
author: ["Bureau of Reclamation"]
issued: 2012
publisher: "U.S. Department of the Interior, Bureau of Reclamation"
report-number: "FIST 1-2; June 2012 cover"
link: "https://www.usbr.gov/power/data/fist/fist1_2/FIST%201-2%20Final%20(1-25-2013).pdf"
tier: 1
bib: "page"
---

# Facilities Instructions, Standards, and Techniques Volume 1-2: Conduct of Power Operations

**Provenance.** Public federal operations manual, read by delegated reader: Appendix F §§P–X, printed pp. 87–93, and disclaimer. URL's 2013 date is not the cover date.

**Who is behind it.** Federal hydropower operator supplying operational engineering guidance; no cyber experiment.

**Notice.** Disclaimer describes the intended Reclamation staff audience as "internal use only" (PDF p. 4). It does not explicitly forbid reproduction or mark this public manual confidential. Full text awaits another lane.

## Facts
- Appendix F §X(4) warns about unintended brake application: "Failure to do so will damage brakes." Electronic-governor failure can apply brakes and fail to start the thrust pump (printed p. 93; PDF p. 101). Original 2012 guidance. ^f1
- §W(7)(b) states: "At slow speeds, the thrust bearing may not have an adequate oil film." (printed p. 93; PDF p. 101). Original rundown-lubrication warning. ^f2

## Views
- Library inference: brake and rundown-pump control are separate survivability candidates from overspeed. Reachability must be established at each site. ^v1

## Summary
Damage prevention extends into shutdown and low-speed operation. Loss of shaft-support functions can matter even after the turbine stops generating. A protection scheme that only enforces maximum speed leaves these functions unassessed.

**Library interpretation:** include safe coastdown in acceptance criteria; identify support that must persist after emergency isolation. Ask which speed signal and actuator chain governs braking and lubrication.

## Key numbers
- June 2012 edition; no measured cyber-damage rate or fleet protection count.

## Methods and limits
Operating guidance with site-dependent responses. No universal mechanical brake permissive is proved.
