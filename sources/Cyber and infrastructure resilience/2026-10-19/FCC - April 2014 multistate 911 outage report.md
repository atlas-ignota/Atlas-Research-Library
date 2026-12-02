---
type: source
kind: report
title: "April 2014 Multistate 911 Outage: Cause and Impact — Report and Recommendations"
author: ["Federal Communications Commission"]
issued: 2014
publisher: "Federal Communications Commission"
link: "https://docs.fcc.gov/public/attachments/DOC-330012A1.pdf"
report-number: "DOC-330012A1; PS Docket 14-72"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["911 outages, provider reliability duties and enforcement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# April 2014 Multistate 911 Outage: Cause and Impact — Report and Recommendations

**Provenance.** Original FCC Public Safety and Homeland Security Bureau investigation, cover dated October 2014. Found through later reliability rules and enforcement citations. Read executive summary, overview, root cause, PSAP consequences and recommendations (especially printed pp.1–3,13,17,22,25–26). The cover does not give a day; no exact release day is inferred from a later citation.

**Who is behind it.** Federal regulator using confidential outage reports, operator submissions, public comments and PSAP/state interviews. Intrado's updated operator counts underlie the principal failed-call number; selected Washington PSAP interviews illustrate effects rather than sample national harm statistically.

## Facts

- The failure began "Just before midnight on Wednesday, April 9, 2014, Pacific Daylight Time" at an Englewood, Colorado routing facility, causing loss of 911 service to more than 11 million people "for up to six hours" (Executive Summary, p.1). Original FCC investigation; retain this report's endpoint wording rather than the different shorthand in later enforcement summaries. ^f1
- The report identifies "81 PSAPs in seven states" and "over 6,600 calls to 911 nationwide" not delivered (Overview, p.3). Footnote 6 explains that Intrado "has since updated the count" from initial reports. As of October 2014, original investigation using Intrado's September 5 update; this is not a unique-caller or injury total. ^f2
- The call-routing module reached a "pre-set maximum of sequential log record numbers" and "ceased generating additional CAMA trunk assignments" (Root Causes, p.13). Original finding: the counter/log limit stopped routing for affected legacy CAMA trunks; IP-enabled trunks through Englewood were not affected (n.38). ^f3
- The system "did not issue any major or critical alarm"; thousands of minor alarms did not attract attention (p.13). Intrado manually failed over to Miami after identifying the issue at approximately 6 a.m. PDT, April 10 (p.13); the delayed switchover "almost immediately restored the service" (p.3). Original investigation; redundant capacity existed but did not produce prompt recovery. ^f4
- Rerouting to another PSAP was not guaranteed to help because the alternate could use "the same ECMC" and suffer the same failure (Impacts on PSAPs, p.17). Original investigation of shared upstream dependency, not proof that every alternative path failed. ^f5

## Views

- FCC warns that remote IP-supported functions and contracting can concentrate critical routing functions and obscure end-to-end accountability (pp.1–2,21–22). This is its mechanism-based assessment of the transition, not a finding that NG911 is intrinsically less reliable in every deployment. ^v1
- FCC recommends improved transition best practices, situational awareness, enforcement where needed and "Contractual Relationship Monitoring" of operational roles and subcontractor oversight (pp.25–26). It calls for clear responsibility from call placement to completion. ^v2

## Summary

The report traces a multistate outage to a software limit inside Intrado's centralized call-routing operation. A module maintaining assignments for legacy CAMA trunks exhausted its sequence of log numbers and stopped assigning those trunks. The failure affected the hybrid transition architecture: it was not an outage of every IP call at the site. The report's updated account is over 6,600 failed calls, 81 PSAPs and seven states, with service loss for more than 11 million people for up to six hours.

Detection and failover were as important as the triggering defect. The alarm system generated numerous minor events without marking the failure as major or critical. A redundant Miami hub was available, but service was not promptly switched to it. Some PSAPs' local fallback arrangements could reach the same failed upstream call-management center, so a nominal alternate destination did not necessarily create an independent emergency-call path.

The Bureau treats the episode as a warning about concentration, software assurance and contractual interfaces during the NG911 transition. It recommends specific operational improvements and clearer accountability among providers and subcontractors. Its account draws on protected NORS submissions and interviews; the public report does not supply a complete public incident dataset or a rigorous harm census. Later enforcement belongs in separate records: [[FCC - Intrado April 2014 outage settlement 2015]] reports a different PSAP total in its own legal text, which is preserved as a discrepancy rather than silently reconciled.

## Key numbers

- Up to six hours; over 11 million people (p.1); fact f1.
- 81 PSAPs, seven states, over 6,600 failed calls (p.3 and n.6); fact f2.

## Methods and limits

Regulator investigation with operator-updated counts and selected public-safety interviews. This note uses narrative counts, not unverified alignment in Tables 1–2. The 2015 Intrado order says 83 PSAPs overall; this reading did not establish the reason for its difference from 81 in the 2014 report. Diagram captions/labels are retained in the full text, while graphical layouts require the PDF.
