---
type: source
kind: legislation
title: "Service Quality and Reliability Standards for Electric Distribution Systems"
author: ["Michigan Public Service Commission"]
issued: 2023-04-10
publisher: "Michigan Department of Licensing and Regulatory Affairs"
link: "https://ars.apps.lara.state.mi.us/Transaction/DownloadFile?EffectiveDate=4%2F10%2F2023&FileName=FinalRule%28s%29.pdf&FileType=FinalRule&ReturnHTML=True&TransactionID=1334"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electricity outage duration and restoration measurement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Service Quality and Reliability Standards for Electric Distribution Systems

**Provenance.** Official filed-rule text, read through the state's HTML rendering of the April 10, 2023 rules, then checked in the downloadable PDF by changing ReturnHTML to False in the same state URL. Found through MPSC reliability-reporting searches and checked against its current reporting portal. These are two renderings of one work. This note describes that edition, not an independently consolidated 2026 code.

**Who is behind it.** Michigan's utility regulator sets minimum distribution-service standards and reporting obligations. This is primary legal text; it does not itself measure utility performance.

## Facts

- The filing stamp reads "April 10, 2023" (cover). Original administrative record, as of that filing. The cover's generic effective-date language has exceptions; this note does not infer a separate effective date from it. ^f1
- Michigan defines CELID using "1 or more sustained interruptions" longer than the indicated duration (R 460.702(d), p.2). Original rule, April 2023: a customer qualifies through an individual long interruption, rather than through an annual sum of shorter outages. ^f2
- Annual reports must include "CELID8hours, CELID24hours" and CELID48hours, alongside CEMI0 through CEMI10+ (R 460.732(p)–(q), p.7). Original requirement, April 2023. These are annual reporting populations; the duration condition remains single interruption. ^f3
- CEMI4 counts "4 or more sustained interruptions" (R 460.702(e), p.2); R 460.722(e)–(f) specifies a calendar year. Original definition and period, April 2023. Sustained means more than five minutes (R 460.702(u), p.3). ^f4
- The interruption clock begins when the utility "is notified or otherwise becomes aware" of loss of service (R 460.702(u), p.3). Original rule, April 2023. This can differ from the physical onset at the meter. ^f5
- Subsequent annual reports are due "75 days" after year end (R 460.731, p.5). Original filing obligation, April 2023. ^f6

## Views

- The rule's performance regime treats recurring and long interruptions as separately reportable service failures, with restoration standards and credits varying by normal, gray-sky and catastrophic conditions (R 460.721–.724, .744–.746). This is a regulatory choice, not evidence that the standards are met. ^v1

## Summary

The Michigan rule supplies a direct public route from customer service histories to annual threshold counts. CELID is the share of served customers experiencing at least one sustained interruption longer than a specified duration; the prescribed duration thresholds are 8, 24 and 48 hours. CEMI4 is a customer-level annual frequency threshold, with a broader CEMI reporting series from zero through ten or more. Neither series exposes customer identities or an individual time series.

The distinction between annual reporting and annual accumulation is essential. The population is reported each year, but the CELID qualification is an individual interruption exceeding the threshold. The later prescribed form explicitly calls this single-interruption CELID and explains deduplication; see [[Indiana Michigan Power - 2024 reliability and customer interruption counts]].

Normal conditions affect at most one percent of customers; gray-sky conditions affect more than one but less than ten percent; catastrophic conditions include severe weather interrupting at least ten percent or specified emergency declarations (R 460.702). These categories are not synonymous with IEEE major-event-day filtering. The rule also distinguishes restoration performance percentages from the number and value of customer credits. Credits are administrative payments, not automatically a census of distinct interrupted customers.

## Key numbers

- CELID: single sustained interruption longer than 8, 24 or 48 hours; annual customer population (f2–f3).
- CEMI4: at least four sustained interruptions per calendar year; sustained threshold exceeds five minutes (f4).
- Subsequent annual filing deadline: 75 days after year end (f6).

## Methods and limits

- The rule contains thresholds and obligations, not observed counts.
- Service restoration means customers regain full use of electric service; the start clock is utility awareness, not necessarily meter-observed physical onset.
- Distribution-service jurisdiction does not itself supply a transmission/generation causal breakdown. The filed reporting form separately excludes other-utility loss of supply from IEEE index calculations.
- No 72- or 168-hour CELID reporting threshold appears in R 460.732(q).
