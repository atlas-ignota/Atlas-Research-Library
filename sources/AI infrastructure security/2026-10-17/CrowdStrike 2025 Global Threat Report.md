---
type: source
kind: report
title: "CrowdStrike 2025 Global Threat Report"
author: ["CrowdStrike"]
issued: 2025
publisher: "CrowdStrike"
link: "https://go.crowdstrike.com/rs/281-OBQ-266/images/CrowdStrikeGlobalThreatReport2025.pdf"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Insider threats and access controls at AI organisations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CrowdStrike 2025 Global Threat Report

**Provenance.** Original official vendor PDF, read FAMOUS CHOLLIMA pp.21–22 and cloud access p.30; counts describe calendar 2024.

**Who is behind it.** A security vendor reporting its own investigations and customer visibility, while selling detection and response services. The sample is not representative of all employers, and overlap with government cases and other vendors is unquantified.

## Facts

- CrowdStrike reports 304 FAMOUS CHOLLIMA incidents, with nearly 40% insider operations. The total includes a separate malware/recruitment-lure campaign. "304 incidents" (p.21). As of 2024-12-31; original vendor incident count; not companies or hires. ^f1

- The insider network obtained software development jobs and used laptop farms; several farms were identified in four U.S. states. "Illinois, New York, Texas, and Florida" (p.22). As of 2024-12-31; original vendor investigation observation. ^f2

- The report describes code/IP exfiltration in some cases, without a numerical victim or volume total. "exfiltration in some cases" (p.22). As of 2024-12-31; original vendor observation. ^f3

- Hired developers accessed cloud accounts, and the report records persistence using an added administrator. "backdoor administrator user" (p.30). As of 2024-12-31; original vendor observation; no case count. ^f4

## Views

- CrowdStrike assesses most insider activity as salary-motivated and placement opportunities as broadly opportunistic. It forecasts continuing cyber and insider campaigns, with very likely confidence, citing operational tempo, success and limited apparent disruption from 2024 actions (p.22). ^v1

## Summary

This report prevents a common overcount: 304 is the number of investigated FAMOUS CHOLLIMA incidents in 2024, not the number of successful workers or victim employers. Nearly 40% are categorized as insider operations. The remainder includes a recruitment-themed malware campaign directed at developers, which is a different initial-access route from getting hired.

For actual placements it describes developer jobs across North America, Western Europe and East Asia, stolen or fraudulent identity material, employer laptops at facilitators’ farms and remote-management installations. A cloud section adds evidence beyond salary fraud: insiders obtained developer cloud access and established a persistent administrator account. This matters because removing a fraudulent employee account may not exhaust the access that employee created, although the source gives no complete case chronology. Code or intellectual-property exfiltration is reported in some cases without a count or stolen-data volume. These are original vendor observations and assessments within its visibility. They cannot be combined numerically with its hunting reports or DOJ employer cohorts, and the report does not supply hiring-to-discovery timestamps or an overall probability of placement, theft or detection.

## Key numbers

- 304 incidents; nearly 40% insider operations (p.21). This does not justify rounding to an exact insider count.

## Methods and limits

- No unique-employer, worker or job denominator; no detection dates, theft totals or quantified overlap. Vendor report with reserved copyright; linked rather than fully reproduced.
