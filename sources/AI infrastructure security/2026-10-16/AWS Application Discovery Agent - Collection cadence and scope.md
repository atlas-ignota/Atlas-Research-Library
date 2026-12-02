---
type: "source"
kind: "webpage"
title: "AWS Application Discovery Agent"
author: ["Amazon Web Services"]
publisher: "Amazon Web Services"
link: "https://docs.aws.amazon.com/application-discovery/latest/userguide/discovery-agent.html"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AWS Application Discovery Agent

**Provenance.** Official live product documentation, found through cloud application-discovery accuracy searches and read with fetch-source on October 16, 2026. No publication date displayed. This page now says Application Discovery Service is closed to new customers and points them to AWS Transform; those separate capabilities were not evaluated here.

**Who is behind it.** AWS documents its own migration product. Technical collection behavior is a vendor statement; no independent accuracy experiment is supplied.

## Facts

- The agent collects process data and "Transmission Control Protocol (TCP) network connections" (Data collected). It runs on each host/VM with root privileges (overview). As of October 16, 2026; original product specification. ^f1
- Polling occurs at "approximately 15 seconds" and results are sent to AWS "every 15 minutes" (Data collected, table legend). As of October 16, 2026; original specification. These are polling/reporting intervals, not time to discover every dependency. ^f2

## Views

- AWS describes the collected data as useful for mapping assets/dependencies and migration planning (How it works). This is a proposed product use, with no measured precision, recall, reference graph or convergence time on this page. ^v1
