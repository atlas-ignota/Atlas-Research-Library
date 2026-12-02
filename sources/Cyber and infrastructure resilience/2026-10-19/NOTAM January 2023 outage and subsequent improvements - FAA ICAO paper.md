---
type: "source"
kind: "report"
title: "NOTAM System in the US: January 11, 2023, Outage and Subsequent Improvements"
author: ["United States of America/Federal Aviation Administration"]
issued: "2023"
publisher: "International Civil Aviation Organization"
link: "https://www.icao.int/sites/default/files/APAC/Meetings/2023/2023%20AAITF18/4-Information%20Papers/IP06-NOTAM-System-in-the-US-January-11-2023-Outage-and-Subsequent-Improvements.pdf"
report-number: "AAITF/18–IP/06"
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

# NOTAM System in the US: January 11, 2023, Outage and Subsequent Improvements

**Provenance.** FAA information paper to ICAO's Aeronautical Information Services/Aeronautical Information Management Implementation Task Force meeting, Bangkok, 19–23 June 2023. Found through the February Senate testimony trail and read all three pages. The cover supplies a meeting date range rather than a distinct day of issuance, so frontmatter records the verified year.

**Who is behind it.** The U.S. FAA reports its own operational response and improvements to an international coordination meeting. It is primary operator evidence, with institutional interest in emphasizing maintained safety and responsive remediation. This is not an independent investigation or a published MITRE report.

## Facts

- Initial trouble predates the January 11 ground stop: "Late on January 10, 2023, the NOTAM system became unreliable" (§2.4, p.2). Technical teams attempted backup switching; the account identifies three backup databases, one in Oklahoma City and two in Atlantic City. As of June 2023; original operator account. For a precise onset see [[NOTAM outage onset - FAA ATCSCC advisory 006 January 2023]]. ^f1
- Apparent restoration was insufficient: "the system appeared to have been restored, but formatting issues persisted" (§2.6, p.2), leading air-traffic leadership to direct a database rebuild. As of June 2023; original FAA reconstruction, without an exact initial restoration timestamp. ^f2
- The nationwide ground stop began at approximately **07:15 EST on 11 January 2023** (§2.7, p.2): "The ground stop paused all commercial flight departures in the United States." Military, medical and law-enforcement flights were exempt. As of June 2023; original operator account; it did not ground aircraft already airborne. ^f3
- The reported rebuild/testing endpoint is **09:07 EST**: "the NOTAM database was fully rebuilt, its resiliency testing was completed, and the nationwide ground stop was lifted" (§2.11, p.2). Individual arrival airports began release about **46 minutes after** the stop began (§2.10). As of June 2023; original operator account. These are system validation/release milestones, not one nationwide return-to-full-capacity timestamp. ^f4
- Aircraft already flying continued to destination, causing surface congestion and sometimes further restrictions: "even required additional airport-specific ground stops to assist with the recovery" (§2.9, p.2). Some flights diverted and subsequently recovered to their destinations. As of June 2023; original FAA account; no end time or quantified downstream delay/cancellation total is provided. ^f5
- Flight plans were preserved by coordinating with **20 domestic area control centres** to "increase a timeout parameter in the Air Traffic Control (ATC) automation system" (§2.8, p.2). As of June 2023; original operator description of the fallback action. ^f6
- The cause finding was explicitly preliminary: contract personnel "unintentionally deleted files while working to correct synchronization between the live primary database and a backup database" (§2.12, p.3). FAA found no evidence of malicious intent or cyberattack (§2.13). As of June 2023; agency finding, later technically refined in the hearing's written answers. ^f7
- FAA reports implemented safeguards: "implemented a synchronization delay" and a protocol requiring "more than one individual to be present and engaged in oversight" for database work (§2.15, p.3). As of June 2023; original implementation claim, without test results or a quantified recurrence rate. ^f8

## Views

- FAA recommends separating a public update hotline from active coordination because the shared hotline was quickly overwhelmed (§2.17 p.3). This is a lesson/recommendation, not evidence two replacement hotlines had been deployed. ^v1
- FAA says nationwide ground-stop exit planning needs to account for airport surface flow and diverted-aircraft recovery (§2.19 p.3). It regards active neighboring-ANSP coordination as helpful (§2.18); these assessments are based on its incident experience, not a comparative trial. ^v2

## Summary

The paper reconstructs both the overnight technical recovery and the morning operational interruption. Backup switching and apparent restoration did not resolve all formatting problems, and the agency rebuilt the database. The report dates the commercial-departure stop approximately 07:15 EST and the completed rebuild/resiliency testing and full stop release 09:07. Some airport release had already begun around 46 minutes into the stop. Existing airborne traffic continued to land, creating congestion, further local stops and diversion recovery requirements; no single final network-capacity recovery time is given.

The agency describes telephone and stakeholder coordination, preservation of existing flight plans through an automation timeout adjustment, and later synchronization-delay and database-oversight controls. Its brief preliminary cause statement should be read with the more detailed Senate written answers, which explain that synchronization was already failing before file deletion. The technical cause cannot be reduced to a correctly synchronized backup simply copying bad data.

This is a strong compact primary account for incident stages and operational lessons, but it supplies no flight-cancellation total and no independent test that the new safeguards eliminated all comparable failures. It also differs from the contemporaneous FAA website about the exact time the ground stop had been lifted; that discrepancy remains unresolved below.

## Key numbers

- About 07:15–09:07 EST: nationwide commercial-departure stop as later reported (§§2.7,2.11 p.2).
- First individual-airport releases: about 46 minutes into the stop (§2.10 p.2).
- Three backup databases, plus coordination with 20 domestic control centres (§§2.4,2.8 p.2).

## Methods and limits

Three-page FAA retrospective, not raw logs or independent audit. A separate [FAA NOTAM Statement](https://www.faa.gov/newsroom/faa-notam-statement), read in this run, has a January 11 subsection labelled **08:50 a.m. EST** saying "The ground stop has been lifted." Its opening says operations are gradually resuming. Later hearing/ICAO accounts instead give **09:07 EST**. This note retains both source claims and does not silently assign a single reconciled timestamp. A later public source is needed to explain whether these refer to different release stages or a reporting error.

## Related sources and full text

- [[FAA NOTAM system failure hearing - February 2023 with written answers]] gives the fuller synchronization-failure finding and one-hour delayed recovery database.
- NOTAM January 2023 outage and subsequent improvements - Full text.
