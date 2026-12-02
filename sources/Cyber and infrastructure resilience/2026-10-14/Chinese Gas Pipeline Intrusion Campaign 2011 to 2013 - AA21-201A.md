---
type: source
kind: report
title: "Chinese Gas Pipeline Intrusion Campaign, 2011 to 2013"
author: ["Cybersecurity and Infrastructure Security Agency","Federal Bureau of Investigation"]
issued: 2021-07-20
publisher: "CISA and FBI"
link: "https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-201a"
report-number: "AA21-201A"
accessed: 2026-10-14
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Chinese Gas Pipeline Intrusion Campaign, 2011 to 2013

**Provenance.** Original joint advisory, retrieved as the agency's archived HTML, marked last revised July 21, 2021; read substantive summary, incident narrative, assessed motives, mitigation and revision sections. Also checked the July 20 date and eight-unknown wording on pp. 1–2 of the [original 11-page PDF](https://www.cisa.gov/sites/default/files/2023-03/AA21-201A_Chinese_Gas_Pipeline_Intrusion_Campaign_2011_to_2013_508c.pdf), another version of this work. The webpage's revision history expressly records correcting eight to seven, although a later narrative sentence still says eight.

**Who is behind it.** CISA/FBI conducted incident response in 2012–2013. The retrospective advisory withholds names and underlying telemetry; it also reports serious logging gaps. Attribution and purpose are agency assessments. This campaign predates, and is not identified here as, Volt Typhoon.

## Facts

- The summary partitions 23 targeted U.S. natural-gas pipeline operators: "13 were confirmed compromises, 3 were near misses, and 7 had an unknown depth of intrusion" (Summary; repeated at start of Technical Details). As of campaign years 2011–2013, published 2021; original government tracking. ^f1
- Later wording differs: "at least 8 of 23 cases (35 percent)" had unknown depth because logs were absent (Technical Details → Threat Actor Activity). Original account; internally inconsistent with the summary's seven. The webpage's Revisions section says it corrected eight to seven; the PDF pp. 1–2 still gives eight in its partition, summing to 24 rather than 23. Do not silently repair the surviving discrepancy. ^f2
- CISA/FBI assess successful access to SCADA networks at several companies; the underlying observational statement is "made no attempts to modify the pipeline operations of systems they accessed" (Threat Actor Activity). Same historical period; original investigation, with missing logs limiting negative inference. ^f3
- One owner received social-engineering calls immediately after removing the intruder and a "system-wide credential reset" (Threat Actor Activity). Original owner report repeated by investigators; **attempted follow-on intelligence gathering**, not documented successful reinfection. ^f4
- A victim reports SCADA decoy content exfiltrated "within 15 minutes" while financial/business decoys were ignored (Exfiltrated Information and Assessed Motives). Original victim observation repeated by agencies; a single case, not a response-time distribution. ^f5

## Views

- CISA/FBI assess strategic ICS access for future physical damage or disruption, reasoning from SCADA-specific theft, compromised corporate/ICS jump points and remote-access information rather than intellectual-property theft (Exfiltrated Information and Assessed Motives). Confidence not quantified. ^v1

## Summary

This historical campaign is the source of the often repeated figure of 23 pipeline operators. It was a 2011–2013 Chinese state-sponsored spearphishing/intrusion campaign, not a count of operators reached by the later Volt Typhoon campaign. The revised webpage describes 13 confirmed compromises, three near misses and seven with unknown depth. Its technical narrative retains a different figure of at least eight unknown-depth cases; the source cannot support a clean partition using that latter number.

The intruders stole operational documents, credentials, dial-up access details and information about ICS permissions and access paths. Agencies assess that several SCADA networks were reached and that the resulting information could support unauthorized physical operations. They report no observed attempt to modify pipeline operations, while acknowledging that absent logs prevented determining some intrusion depths and persistent impacts.

This is a useful predecessor for destructive prepositioning and for the limits of eviction evidence. Agencies supplied incident response and remediation assistance, but provide no final count of fully cleared operators. One organization reported suspicious calls seeking defensive details immediately after removing intruders and resetting credentials. That shows continuing interest after remediation, not a demonstrated successful return.

## Key numbers

- 23 targeted; 13 confirmed; three near misses; seven unknown in the revised Summary/Technical Details opening (f1).
- At least eight of 23, labelled 35%, unknown in the later narrative (f2).
- One victim's SCADA decoys taken within 15 minutes (f5).

## Methods and limits

Retrospective government incident-response synthesis with substantial missing logs and anonymized victims. Historical IOCs are expressly for awareness. No eviction denominator, recurrence rate or verified modern residual-access claim.
