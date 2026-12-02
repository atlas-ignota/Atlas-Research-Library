---
type: "source"
kind: "report"
title: "Annual outage analysis 2025"
author: ["Donnellan, Douglas","Lawrence, Andy","Weinschenk, Rose"]
issued: "2025-05-02"
publisher: "Uptime Institute"
link: "https://intelligence.uptimeinstitute.com/resource/annual-outage-analysis-2025"
report-number: "UII Keynote Report 173"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Datacentre outages and downstream service restoration"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Annual outage analysis 2025

**Provenance.** Uptime’s original annual analysis; read the freely published nine-page executive summary/sample and report metadata page, not the subscription-only full 26-page report. Followed from power-vulnerability sources citing Uptime. Figures 3 and 4 visually checked against the PDF page.

**Who is behind it.** Uptime research analyst Douglas Donnellan, executive director of research Andy Lawrence and research associate Rose Weinschenk. Uptime provides data-centre standards, certification, consulting and subscription research; it benefits commercially from resiliency work. It is the survey producer, not a government incident census.

## Facts

- Figure 3 asks for the “primary cause of your data center’s most recent impactful incident or outage?” (public summary p.6; original report p.10). In the 2024 annual survey, n=97: “Power” 54%, “Cooling” 13%, “IT systems (hardware/software)” 11%, “Network” 12%. As of the 2024 survey, published May 2025; original respondent distribution, chart colors/labels visually verified. These are not counts of every outage in 2024. ^f1
- Figure 4 instead asks about the “most common cause of any IT service outages” over the prior three years (public summary p.6). In the 2025 Resiliency Survey, n=412: power 18%, cooling 7%, networking/connectivity 30%, IT system/software 23%, no IT outages 10%, third-party 8%, other 4%. As of the 2025 survey; original, visually verified. The inclusion of no-outage respondents and broader service boundary materially changes the denominator. ^f2
- Uptime says “In 2024, we collected details of 119 outages” (public summary p.5, Table 3). As of 2024; original collection of public reports, distinct from survey responses. Its warning is explicit: “The numbers do not necessarily represent the underlying number of outages.” ^f3
- The public summary says the full work is a “26-page report” (p.2). As of May 2025; access/scope fact. Detailed component-cause tables and the full methodology appendix were not obtained this run. ^f4

## Views

- Uptime assesses power as the leading cause of serious/severe data-centre outages, with network and IT complexity rising. It warns all outage-tracking methods face uncertain, sensitive and incomplete reporting (Key findings, p.2). ^v1

## Summary

The main value is a clear separation of three evidence streams. A small annual-survey subset reports each respondent’s most recent impactful data-centre incident: power accounts for 54% and cooling for 13%. A larger, separate resiliency survey asks for the most common cause of broader end-to-end IT outages over three years, producing 18% power and 7% cooling. A third stream collects publicly reported incidents, totaling 119 in 2024. None is a representative global count of every power or cooling failure.

The differing results are compatible with different boundaries and respondent selection. Data-centre facility failures feature more prominently in the impactful-building question, while network causes lead the broader service question. Survey recall and incomplete public disclosure constrain both. The executive summary does not establish which cooling failures involved controls, mechanical faults, grid problems or malicious action, and supplies no equipment-destruction rate. The free document is an excerpt package; conclusions from the unavailable detailed component tables should not be attributed to this session.

## Key numbers

| Survey/question | n | Power | Cooling |
|---|---:|---:|---:|
| 2024 annual survey, latest impactful data-centre incident, Fig.3 | 97 | 54% | 13% |
| 2025 resiliency survey, most common IT-service cause over three years, Fig.4 | 412 | 18% | 7% |

## Methods and limits

- Voluntary/retrospective responses; separate public-report collection; no defensible conversion of these percentages into global incident counts.
- PDF charts checked visually because extracted text shifts values. Full report and methods appendix inaccessible without membership/subscription.
