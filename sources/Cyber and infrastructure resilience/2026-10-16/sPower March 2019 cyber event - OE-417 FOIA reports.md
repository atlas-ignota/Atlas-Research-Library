---
type: "source"
kind: "report"
title: "Electric Emergency Incident and Disturbance Report: sPower, March 5, 2019"
author: ["sPower"]
publisher: "U.S. Department of Energy; FOIA release hosted by the National Security Archive"
link: "https://nsarchive.gwu.edu/document/19698-us-department-energy-oe-417-electric"
accessed: "2026-10-16"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-grid cyber incident reporting and observed impacts"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
issued: "2019-03-09"
status: unreviewed
standing: noncanonical
---

# Electric Emergency Incident and Disturbance Report: sPower, March 5, 2019

**Provenance.** Redacted original company OE-417 filed with DOE, obtained through the National Security Archive's October 31, 2019 release. Delegated reader visually read final pp.1–4 and initial/update pp.1–3; parent checked rendered final pp.1,3. Helper text extraction produced only form feeds, so a reliable full-text transcription is still wanted. This is the final version of one report, not three separate incidents.

**Who is behind it.** sPower's own near-contemporaneous mandatory incident submission; DOE holds it, and the independent National Security Archive obtained/releases it. It is not an independent forensic audit. Narrative is redacted and no raw logs were released in the material read.

## Facts
- Final submission is dated March 9, 2019, 12:53 p.m.; event interval is March 5, 09:12–18:57 Mountain (final pp.1,3). California Kern/Los Angeles, Utah Salt Lake and Wyoming Converse Counties are named (p.3). Original company report, final filing date. ^f1
- The form checks both "Cyber event that causes interruptions of electrical system operations" and the potential-impact cyber criterion (p.1). It marks OT cyber cause and Other impact, with comments, rather than checking the separate monitoring/communications-degradation impact box (p.3). Original checkbox evidence, visually checked. ^f2
- Demand loss and customers affected both have "Zero" checked (p.3, rows H/I). The comments say "Firewall reboots resulted in brief communications outages", described as approximately five minutes or less between field devices, sites and sPower's control center. Original company account; actual visibility/communications disruption without a documented customer outage. ^f3

## Views
- The submitter's initial assessment attributes the reboots to a firewall exploit/denial of service and records testing/deploying a corrective update (p.3). This is company/vendor diagnosis as recorded then; adversary identity, targeting intent and capacity exposed are not established by the released material. ^v1

## Summary
The report directly documents the March 2019 operational-communications incident usually called the sPower attack. Its original checkboxes are more precise than later headlines: a cyber event interrupted electrical-system operations, OT was involved, and communications repeatedly failed, but both demand loss and customers affected were marked zero.

The released sequence has an initial alert, an update and a final report. All refer to one underlying event. The final start/end times span nine hours forty-five minutes, while the separate NERC lesson describes ten hours and a DOE email describes twelve hours of intermittent activity. These are differing contemporary accounts of an intermittent sequence and must not be converted into a ten- or twelve-hour blackout.

The evidence is incomplete. Schedule 2 is redacted; the public extract does not reveal raw firewall logs, attacker identity or a verified amount of megawatts exposed. A frequently repeated 500 MW figure was not supported by the primary pages read. The linked NERC lesson supplies a stronger mechanism and resilience account, including communications surviving at sites with redundant firewall pairs.

## Key numbers
- March 5, 2019, 09:12–18:57 Mountain: final p.3; 9h45 calculated span.
- Zero MW demand loss and zero customers: p.3, rows H/I.
- Individual communications outages approximately five minutes or less: p.3 comments.

## Methods and limits
Scanned redacted form checked visually; OCR/extraction was empty. No continuous-outage inference or capacity estimate. Conditional FOIA-confidentiality language on the form is distinct from the public redacted release. Personal contact fields were not transcribed.

## Other versions of the same work
- [Initial alert, March 7, 2019, 5:52 p.m.](https://nsarchive.gwu.edu/document/19695-us-department-energy-oe-417-electric).
- [Update, March 8, 2019, 3:58 p.m.](https://nsarchive.gwu.edu/document/19696-us-department-energy-oe-417-electric).
- [Final report PDF](https://nsarchive.gwu.edu/sites/default/files/documents/6535013/US-Department-of-Energy-OE-417-Electric.pdf).
- Release context: [Attackers Trigger Firewall Reboot to Briefly Interrupt Power Company Network](https://nsarchive.gwu.edu/news/cyber-vault/2019-10-31/attackers-trigger-firewall-reboot-briefly-interrupt-power-company-network), edited by Michael Martelle, October 31, 2019. Gateway page is provenance, not another incident.
