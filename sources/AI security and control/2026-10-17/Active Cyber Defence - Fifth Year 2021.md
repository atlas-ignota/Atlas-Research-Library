---
type: source
kind: report
title: "Active Cyber Defence: The Fifth Year"
author: ["National Cyber Security Centre"]
issued: 2022-05-10
publisher: "National Cyber Security Centre"
link: "https://www.ncsc.gov.uk/files/ACD-The-Fifth-Year-full-report.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Malicious-site takedown latency and service coverage"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
license: "Open Government Licence v3.0 (NCSC text; excludes third-party material and logos)"
---

# Active Cyber Defence: The Fifth Year

**Provenance.** Official report and NCSC publication listing. Read introduction, Takedown pp.4–21 and PDNS pp.32–36; other services not fully reviewed.

**Who is behind it.** NCSC self-report with Netcraft takedown telemetry; mechanisms, targeting and coverage change during the programme. No independent attribution of reduced harms.

## Facts

- For calendar 2021, "2.7M campaigns (3.1M URLs)" were taken down (p.4); the report again defines an attack as a single URL and an attack group as related campaign URLs. Original agency aggregate, distinct from notices or national legal orders. ^f1
- The report attributes much growth to full-year work against extortion mail servers and celebrity-endorsed investment scams, which "generate a proportionally large number of takedown records" (p.4). Original scope/composition explanation. ^f2
- Additional SERS-derived phishing removals numbered "24,972 phishing campaigns" with "7 hours 30 minutes" median availability (p.21). Original 2021 attribution cohort; not all 2.7 million campaigns. ^f3
- Across June 2016–2021, the service reports "3,729,404 campaign groups" comprising 5.8 million URLs and 2,019,550 IP addresses (p.21). Original cumulative service count, not a 2021-only total. ^f4

## Views

- NCSC presents public reporting and category selection as ways to align takedowns with reported financial harms, and encourages similar national services (p.21). No quantified causal effect on losses is established here. ^v1

## Summary

The fifth report records an expanded, heavily automated takedown operation. Its 2021 headline is 2.7 million campaign groups and 3.1 million URLs removed. The report explains that two high-volume categories ran for more of the year, producing many records and driving much of the increase. These records do not all represent phishing sites and are not a count of compulsory government notices.

The report also distinguishes intake and attribution. SERS referrals led to an additional 24,972 phishing campaigns with a median availability of seven hours thirty minutes, while the all-service cumulative count from June 2016 reached 3,729,404 groups. That cumulative total covers 5.8 million URLs and about two million IP addresses; neither is a count of distinct attackers or verified victims saved.

For infrastructure response, the source demonstrates a durable service using discovery, evidence and provider relationships at scale. Its outcome series remains sensitive to what the service chooses to seek out and which types of artifacts it records. Individual category rows are revised in the following annual report, so historical detail should be tied to its edition. The broad totals can be compared only with matching definitions and calendar windows.

## Key numbers

2021: 2.7 m groups/3.1 m URLs; SERS-attributed additional 24,972 phishing campaigns/7 h 30 m median; June 2016–2021 cumulative 3,729,404 groups (^f1,^f3–f 4).

## Methods and limits

Scoped self-report. Counted attack artifacts, selection changes and campaign grouping do not identify harmed people, rejected notices or causal loss reduction. Later report revises some prior-year category counts.
