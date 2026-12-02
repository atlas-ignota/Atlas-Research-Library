---
type: "source"
kind: "report"
title: "GitHub Availability Report: July 2024"
author: ["Oleksy, Jakub"]
issued: "2024-08-14"
publisher: "GitHub Blog"
link: "https://github.blog/news-insights/company-news/github-availability-report-july-2024/"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# GitHub Availability Report: July 2024

## Provenance

Read the substantive monthly report and fetched text, with particular attention to July 13, 16 and 18. Found while tracing downstream Azure OpenAI impact. Matching Azure PIR 4L44-3F0 supplies a plausible provider identity for July 13; GitHub itself says only partner service.

## Who is behind it

GitHub operates Copilot, code scanning and Actions and reports its own service performance. Its operator-level metrics are more informative than generic news coverage but have no public raw request series.

## Facts

- July 13 Copilot Chat errors peaked at 63%; code-completion errors reached 1.16%. Traffic rerouting during 01:00–02:00 UTC reduced Chat errors below 6%, approximately 59–119 minutes after its 00:01 impact onset. Exact anchor: "it peaked at 63%" (July 13 00:01 UTC). As of 2024-07-13. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- Security autofix suggestions were dropped from 00:01 to 12:38, then delayed but eventually completed through 21:38 UTC. Recovery therefore differed by workflow. Exact anchor: "dropped suggested fixes" (July 13 00:01 UTC). As of 2024-07-13. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

- During a separate July 18 upstream network incident, Copilot Chat rerouted to other regions after 20 minutes and completions after 45 minutes. Exact anchor: "after 20 minutes" (July 18 22:47 UTC). As of 2024-07-19. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f3

## Views

- GitHub says it is improving rerouting, reconnection/circuit-breaking and replication/failover workflows (each incident's remediation). These are future actions rather than demonstrated later results; confidence is not quantified. ^v1

## Summary

The report supplies unusually concrete downstream measurements. During the July 13 cleanup failure, rerouting brought Copilot Chat's error rate down substantially within the first two hours, long before the 19:27 end of the Copilot degradation interval. The destination model and provider are undisclosed. This proves useful rerouting, not that a different model replaced the failed one.

The security workflow had a longer and qualitatively different loss: some code-scanning autofix suggestions were dropped for 12h37, while later work was delayed until 21:38. A separate July 16 incident made Chat reject nearly all requests after reconnections overwhelmed a dependency. On July 18, regional rerouting took different times for Chat and completions. For withdrawal policy, these cases argue for measuring each dependent workflow and its recovery endpoint rather than equating an overall product status with restored useful work. They do not estimate financial losses or the industry share capable of substitution.

## Key numbers

- July 13: peak Chat errors 63%, post-reroute below 6%; completions reached 1.16%, incident section (f1).
- 12h37 dropped-autofix interval; another 9h of delayed suggestions, calculated from 00:01/12:38/21:38 (f2).
- July 18: 20-minute Chat and 45-minute completion reroutes (f3).

## Methods and limits

- No count of affected organizations, requests or lost suggestions. Destination providers/models are unspecified.
- July 13 heading and body align at 19h26, but autofix delays extend past that interval; do not collapse them. July 16 heading says 149 minutes while body 00:30–03:07 implies 157; no corrected duration is inferred here.
