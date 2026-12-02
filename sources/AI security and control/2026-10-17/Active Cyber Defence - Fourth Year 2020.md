---
type: source
kind: report
title: "Active Cyber Defence: The Fourth Year"
author: ["National Cyber Security Centre"]
issued: 2021
publisher: "National Cyber Security Centre"
link: "https://www.ncsc.gov.uk/files/Active-Cyber-Defence-ACD-The-Fourth-Year.pdf"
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

# Active Cyber Defence: The Fourth Year

**Provenance.** Read introduction and Takedown pp.6–24, with focus on definitions, expansion and removal times. Table 1 on p.6 checked against a rendered PDF page. Report year is 2020; issued year taken from the report’s publication context, not a crawl timestamp.

**Who is behind it.** NCSC evaluates its own ACD services; Netcraft operates the takedown service. Primary service telemetry, without an independent causal design.

## Facts

- An "attack" is one campaign URL; an "attack group" comprises the campaign’s associated URLs (p.6). Original service counting definition for calendar 2020. ^f1
- 2020 total: "700,595 campaigns (1,448,214 URLs)" taken down (p.6). Including newly covered types, median attack availability was 44 hours and 33.4% of URLs were down within 24 hours; excluding new types, 91,629 campaigns/311,363 URLs, 17 hours and 55.5% (Table 1, p.6; rows and columns visually checked). Original agency outputs, not legal orders or persons protected. ^f2
- For government-themed phishing, NCSC reports "11,286 UK government phishing campaigns" comprising 59,435 URLs, median availability 21 hours, 52% down within 24 hours "of discovery" (p.7). Original calendar-2020 cohort, narrower than all takedowns. ^f3
- The headline increase was enabled by "a wider set of takedown measures" and newly covered scam categories (p.6). Original explanation of a denominator change, rather than a constant-cohort effectiveness result. ^f4

## Views

- NCSC hopes the interventions reduced potential harms and attacker returns (p.24); it does not offer a counterfactual estimate of losses prevented. ^v1

## Summary

The fourth annual report is valuable because it publishes both headline totals and a comparison excluding newly added attack types. The service reports 700,595 campaign groups and 1,448,214 URLs taken down in 2020, a large increase over 2019. Much of that increase came from expansion into high-volume categories, including fake shops and celebrity-endorsement scams. Counts of campaigns, URLs and IP addresses therefore describe different objects, and the apparent growth does not isolate more effective enforcement.

The same scope issue affects speed. With the new categories included, the overall median attack availability was 44 hours and one-third of URLs disappeared within 24 hours. Restricting the 2020 set to the older categories gives 17 hours and 55.5%, still worse than the corresponding 2019 figures. The government-themed phishing cohort had its own values: 11,286 campaigns across 59,435 URLs, 21-hour median and 52% down within a day of discovery.

The service is run through Netcraft and host/owner notifications. These are service outcomes rather than counts of compulsory national directions. Disappearance also does not itself identify which notice or actor caused removal. The report provides a useful baseline and openly shows scope and latency complications, but it does not supply an independent causal estimate of harm avoided.

## Key numbers

Calendar 2020: 700,595 campaigns/1,448,214 URLs; all-category median 44 h/33.4% within 24 h; comparable-category median 17 h/55.5%; HMG-phishing median 21 h (^f2–f 3).

## Methods and limits

Discovery-to-removal clock specified for phishing; overall table calls its metric attack availability. Scope expanded. Do not equate service URL records with served legal notices or unique infrastructures.
