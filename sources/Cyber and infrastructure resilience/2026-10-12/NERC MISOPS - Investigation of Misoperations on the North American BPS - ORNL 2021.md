---
type: source
kind: report
title: "NERC MISOPS"
author: ["Sticht, Chris"]
issued: 2021-12-13
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "http://dx.doi.org/10.2172/1836418"
report-number: "ORNL/SPR-2021/2345"
doi: "10.2172/1836418"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: report
oa-url: "https://www.osti.gov/biblio/1836418"
oa-version: "submittedVersion"
bib-checked: 2026-10-13
full-text-checked: 2026-10-13
---

# NERC MISOPS: Investigation of Misoperations on the North American BPS

**Provenance.** DOE-commissioned MIDAS analysis; delegated NERC reader examined methods/tables, and parent reread central passages. DOI: [10.2172/1836418](https://doi.org/10.2172/1836418), corroborated by [institutional metadata](https://inl.elsevierpure.com/en/publications/nerc-misops/).

**Who is behind it.** ORNL researcher; DOE Office of Electricity funding, UT-Battelle management. Independent of relay vendors, reliant on sanitized NERC reporting.

## Facts
- SQL analysis covers 2016–2020; percentages "represent the percentage against the total reported misoperations" (§5.2, PDF p. 16). Original analysis of NERC data. ^f1
- Technology shares: digital 58.53%, EM 17.66%, static 4.89%, NULL 11.80%, N/A 6.26% (Table 6). Exact column: "Pct". Observation window 2016–2020. ^f2
- Relay-failure/malfunction shares of all misoperations: digital 9.75%, EM 6.58%, static 2.13% (Table 10); unnecessary trips 95.50% (Table 3). Exact cause: "Relay failures/malfunctions". Original analysis, 2016–2020. ^f3

## Views
- Sticht tentatively attributes digital prominence to proliferation and settings complexity (§5.2); no quantified causal confidence. ^v1

## Summary
The later MIDAS analysis does not resolve the installed-population gap in the 2013 NERC study. Its percentage tables describe the distribution of reported incidents. A technology's large share can reflect extensive deployment, many configured functions, different operating opportunities, or greater intrinsic vulnerability. The table alone cannot distinguish those explanations.

**Library interpretation:** the report should update the historical incident mix without becoming a national relay failure-rate table. Dividing hardware-related incidents by all incidents estimates a share of the problem, whereas dividing failures by device-years estimates a different quantity. Dividing incorrect operations by relevant demands estimates another. These distinctions remain necessary even when a report calls its source a reliability database.

For the proposed hardwired layer, ordinary protection records provide useful failure hypotheses and commissioning priorities. They do not quantify the probability that a particular independent interlock will remain effective after software compromise. An added layer could improve protection against hostile control while introducing an unnecessary-trip pathway during normal operation. Assessing that tradeoff requires its actual operating logic, demand profile, shared dependencies and maintenance history.

Future analysis should obtain technology and model inventories, installation/removal dates, and records of defects found before an incident. It should retain repeated events and successful backup interventions separately. These are recommended extensions to the measurement design, not findings from an exposure-normalized analysis in this report.

## Key numbers
- Tables 6/10: incident shares, not device-years or demands (^f2–^f3).

## Methods and limits
- Sanitized MIDAS, spreadsheet/Access SQL grouping; no installed-technology or technology-operation denominator. Public aggregate findings only.
