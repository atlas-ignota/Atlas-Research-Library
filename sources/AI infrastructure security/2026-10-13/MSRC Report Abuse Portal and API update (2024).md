---
type: "source"
kind: "post"
title: "What’s new in the MSRC Report Abuse Portal and API"
author: ["Microsoft Security Response Center","Arora, Neha"]
issued: 2024-07-03
publisher: "Microsoft Security Response Center"
link: "https://www.microsoft.com/en-us/msrc/blog/2024/07/whats-new-in-the-msrc-report-abuse-portal-and-api"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Abuse reporting and provider response"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MSRC Report Abuse Portal and API update

**Provenance.** Official update read directly, including incident categories and evidence fields. Page byline MSRC; signed by Neha Arora.

**Who is behind it.** Microsoft product team; Arora is Senior Product Manager. Interface announcement contains promotional claims of faster response without outcome measurements.

## Facts

- Portal permits ten IPs/URLs per incident; API supports them "without any restrictions on the number" (Reporting Multiple IPs and URLs). Original July 2024 announcement. ^f1
- URL categories include "Responsible AI"; OAuth reports require application ID, incident date, reason and details (incident list/Reporting Suspicious OAuth Applications). Same announcement, original. ^f2
- Batches must share an incident type; mixed types can become "non-actionable" (How to add multiple IPs and URLs). Same announcement, original. ^f3

## Views

- MSRC expects streamlined investigations and quicker response; no measured effect or stated confidence. ^v1

## Summary

An official portal/API accepts IP abuse, malicious URLs and suspicious Entra OAuth applications. The article links its Swagger endpoint.

This is a concrete automated reporting channel with an AI-related category, but that category alone does not define an AI containment threshold. A report may request investigation without obligating suspension. The useful next step is to establish which evidence and provider policy produce an action, then measure the interval to its verified technical effect; the announcement supplies neither result.

## Key numbers

- Ten targets via portal; no announced API target-count restriction: ^f1.

## Methods and limits

Read documentation only; no report submitted. No trusted-CERT action entitlement, response SLA, indemnity or appeal specified here.
