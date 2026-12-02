---
type: "source"
kind: "post"
title: "Slack’s Outage on January 4th 2021"
author: ["Nolan, Laura"]
issued: "2021-02-01"
publisher: "Slack Engineering"
link: "https://slack.engineering/slacks-outage-on-january-4th-2021/"
accessed: "2026-10-16"
tier: 3
areas: ["AI security and control"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://slack.engineering/slacks-outage-on-january-4th-2021/"
---

# Slack’s Outage on January 4th 2021

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://slack.engineering/slacks-outage-on-january-4th-2021/). Scope: Original article byline/date, full incident prose and proposed remediation; figures not visually inspected.

## Who is behind it

Slack Senior Staff Engineer Laura Nolan reports employer's incident; not an independent audit.

## Facts

- Slack's "dashboarding and alerting service became unavailable" during initial response; consoles, logs and direct metric queries remained (incident prose paragraphs 3–5). Original operator report about 2021-01-04, published 2021-02-01. ^f1
- Responders' "SSH sessions ended abruptly" when instances were deprovisioned; downscaling was disabled (paragraph 10). Original operator account of 2021-01-04. ^f2

## Views

- Nolan proposes removing monitoring's network dependency and retesting provisioning; this post establishes plans, not completed remediation. ^v1

## Reading limits

No isolated delay estimate for responder lockout; restoration milestones differ by function.
