---
type: "source"
kind: "report"
title: "The Federal Aviation Administration’s NOTAM System Failure and Its Impacts on a Resilient National Airspace"
author: ["United States Senate Committee on Commerce, Science, and Transportation"]
issued: "2024"
publisher: "U.S. Government Publishing Office"
link: "https://www.govinfo.gov/app/details/CHRG-118shrg57389"
report-number: "S. Hrg. 118–489"
accessed: "2026-10-19"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Air traffic service outages and contingency readiness"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Federal Aviation Administration’s NOTAM System Failure and Its Impacts on a Resilient National Airspace

**Provenance.** Official hearing record for 15 February 2023, published in 2024 according to the title page. Found by following the FAA testimony and read the opening, NOTAM fallback discussion, and relevant written answers pp.148–151. Written answers have no individual submission dates; do not treat them as statements delivered on the hearing day. Full PDF was fetched through the prescribed helper and checked for title, pagination and restrictive notices.

**Who is behind it.** The Senate committee publishes political questioning and FAA acting administrator Billy Nolen's oral evidence plus later agency answers. FAA is explaining its own failure; questions can contain allegations or imprecise causal assumptions that the answers explicitly correct. This is a primary oversight record, not the underlying MITRE technical investigation.

## Facts

- In opening remarks, chair Maria Cantwell reported **more than 1,300 flights cancelled** and **more than 9,500 delayed** following the January 11 event: "More than 1,300 flights were canceled and more than 9,500 were delayed" (p.1). As of the 15 February 2023 hearing; repeated incident totals, with no original flight-data producer, measurement cutoff or attribution method supplied in the passage. These are not independently verified counts in this note. ^f1
- FAA describes unauthorized maintenance: "While performing unapproved corrective maintenance, the contractor inadvertently deleted files. This is not an approved procedure" (written response to Senator Kyrsten Sinema, Q1, p.148). As of undated written response published in 2024; original agency investigation account. ^f2
- FAA corrects an oversimplified synchronization story: "The deletion of files did not disrupt synchronization. Lack of synchronization existed before the outage, and was not caused by deleting the files" (written response to Senator Raphael Warnock, Q1, p.149). It says some secondary databases had not been synchronizing and deletion removed the operational system's only set of files. As of undated written response published in 2024; original FAA finding, not a claim that fully functioning backups all copied a deletion. ^f3
- The deleted/moved item was an Oracle database data file holding tables, indexes and other database objects (Warnock Q1 p.149): "The Oracle data file is a physical file that stores data." As of the written response; agency technical description, not just deletion of ordinary NOTAM notices. ^f4
- Access extended beyond the two personnel discussed orally: "total eight contractors" had complete system access; under new controls, federal employees directly oversaw and approved their maintenance/modification work (Warnock Q4/Q5 p.150). As of undated written response; original agency access/control statement. This is a reported permission count, not a count of personnel blamed for the event. ^f5
- Recovery architecture was modified so one disaster-recovery database remained near real-time while another applied changes with **one-hour delay**: "a second one is configured to apply changes with a one-hour delay" (Warnock Q6 p.150). FAA also reports synchronization monitoring and a backup way for operators to obtain new/modified NOTAMs if primary, secondary and disaster-recovery systems fail. As of the written response; implementation claims without published test evidence. ^f6
- FAA explicitly calls this a compound failure: "The contractor error in deleting the active database, compounded by a synchronization failure, was a failure that spanned multiple, normally redundant, systems and processes" (Warnock Q7 p.151). As of undated written response published in 2024; original agency characterization. ^f7
- Investigation status was limited: "The MITRE investigation has completed, and briefings to FAA leadership are in progress" (Warnock Q8/Q9 p.151). FAA said it would analyze recommendations after receiving the final report. As of the written response; this does not establish recommendation acceptance, public report availability or closure. ^f8
- Nolen identified alternate information routes: "One is by calling, one is talking to air traffic control, one is talking to the facilities that you may be going to or are en route" (exchange with Senator Jacky Rosen, p.133). Rosen described crews using telephone backup during January's outage. As of the hearing; original testimony, with no measured phone-channel throughput or assurance it carried every required update. ^f9

## Views

- Cantwell and other senators press the FAA to demonstrate true operational redundancy and to examine other single points of failure. Nolen says an FAA/MITRE review is examining critical systems and resilience (oral questions and answers). These are oversight demands and agency assurances, not proof no additional common-mode failures exist. ^v1
- FAA argues delayed replication and federal oversight reduce repeat-deletion risk (written answers pp.148–151). The record provides no failure-injection results, service-level guarantee or measured manual-fallback capacity supporting a quantified confidence level. ^v2

## Summary

The written answers provide a materially more precise failure account than early press explanations. A contractor undertaking unapproved corrective maintenance accidentally deleted or moved a critical Oracle data file. Synchronization to some secondary databases was already defective; the file deletion therefore removed the only operational copy. The FAA explicitly denies that the deletion itself caused the synchronization failure and describes a compound breakdown across normally redundant systems and processes.

New controls included direct federal oversight and approvals for eight contractors with broad system access, monitoring of synchronization, and a disaster-recovery database configured with a one-hour delay alongside a near-real-time copy. The agency also reports developing an additional route for obtaining new or modified NOTAMs under a wider system failure. These are implementation statements, not independent demonstrations of failover reliability.

The hearing also provides a telephone-fallback description and Cantwell's reported cancellation/delay totals. Neither establishes exact throughput, all-incident attribution or a national full-capacity recovery timestamp. The later written response says MITRE had completed its investigation while FAA leadership briefings continued, with final recommendations still to be received and analyzed. That passage cannot be used as evidence all recommendations were implemented.

## Key numbers

- More than 1,300 cancellations and 9,500 delays: Cantwell's opening, source/time-window not disclosed (p.1).
- Eight contractors with complete access: permission population, not incident-causing headcount (p.150).
- One-hour delayed application to a disaster-recovery database, alongside a near-real-time copy (p.150).

## Methods and limits

Public oversight record with different speakers and evidence dates; the written answers are not dated separately. This reading focuses on the incident-relevant portions and does not validate unrelated testimony in the full retained record. No underlying MITRE report, raw database logs or post-change test results were obtained. Exact recovery-clock discrepancy between FAA's January statement and later accounts is recorded in [[NOTAM January 2023 outage and subsequent improvements - FAA ICAO paper]].
