---
type: "source"
kind: "report"
title: "An update on recent GPS timing issues: a) June 2015 leap second b) January 26, 2016 error"
author: ["Dagle, Jeff"]
issued: "2016"
publisher: "Pacific Northwest National Laboratory / NASPI"
link: "https://www.naspi.org/sites/default/files/2026-06/pnnl_dagle_gps_timing_issues_20160323.pdf"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# An update on recent GPS timing issues: a) June 2015 leap second b) January 26, 2016 error

**Provenance.** Read all four slides of Dagle's March 2016 International Synchrophasor Symposium presentation. Cover and footer show different March days, so issued is given only as 2016; the 2026 URL folder is not its publication date. Found by following NASPI's timing-incident trail.

**Who is behind it.** PNNL's chief electrical engineer and electricity-infrastructure resilience team lead, reporting feedback from the NASPI community. Respondent identities and sample size are not supplied; this is primary collected industry feedback rather than a complete operator survey.

## Facts

- NASPI received "Several reports" after the January 26, 2016 glitch (slide 3). As of March 2016; original summary of reports received, not a count of every affected utility. ^f1
- Observed consequences were "loss of time synchronization alarms" (slide 3). As of the January event feedback; original collected reporting. ^f2
- The slide explicitly says "There were no significant impacts" on measurement error and/or operations (slide 3). As of March 2016; bounded by its unspecified reporting sample. ^f3

## Views

- Dagle attributes the limited January consequences to the small error magnitude (slide 3). No quantified receiver sensitivity or sector-wide confidence interval is given. ^v1

## Summary

The presentation treats the June 2015 leap second and January 2016 GPS error as separate events. For the leap second, reports included problems and uneventful transitions, and updated clock firmware was associated with fewer problems. For January 2016, the report is notably narrower: loss-of-synchronization alarms were observed, without significant measurement or operational effects among the reports received.

This is direct evidence against casually describing January 2016 as a demonstrated grid blackout or protection misoperation. It is not proof that no electricity-sector device anywhere was affected: reporting was voluntary/unspecified, and neither a sampling frame nor the underlying logs are provided. The slide does not supply the widely reported microsecond offset or a restoration chronology, so those numbers are not added from recollection.

## Key numbers

- Event date: January 26, 2016 (cover and slide 2); four slides. No respondent denominator or measured holdover duration.

## Methods and limits

Community feedback summarized by a technical lead. No instrument traces, affected station list, individual clock models or installed backup count. Do not merge this event with BPA's GPS satellite-test incident.
