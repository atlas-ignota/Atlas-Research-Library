---
type: source
kind: report
title: "Detecting and countering malicious uses of Claude: March 2025"
author: ["Anthropic"]
issued: 2025-04-23
publisher: "Anthropic"
link: "https://www.anthropic.com/news/detecting-and-countering-malicious-uses-of-claude-march-2025"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Provider misuse investigations and access enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Detecting and countering malicious uses of Claude: March 2025

**Provenance.** Original first Anthropic report: title says March 2025, publication date is April 23, 2025. Fetched and read, with the three-page April 2025 [influence-network supplement](https://cdn.sanity.io/files/4zrzovbb/website/45bc6adf039848841ed9e47051fb1209d6bb2b26.pdf), by Ken Lebedev, Alex Moix and Jacob Klein. The supplement elaborates the same campaign. Full text of main report: Detecting and countering malicious uses of Claude - March 2025 - Full text.

**Who is behind it.** Anthropic's Safeguards/Threat Intelligence team reports privileged customer telemetry and its own enforcement. The company promotes safeguards and defensive tooling; no independent detection or cessation audit is supplied. Several real-world outcomes are explicitly unconfirmed.

## Facts

- The intelligence program seeks “harms not caught by our standard scaled detection” (overview); it combines Clio, hierarchical summarization and classifiers with investigation. As of April 23, 2025; original description of developer-origin detection, not a per-case classifier performance result. ^f1
- The camera-credential case states “we banned the account associated with building these capabilities” (case section). As of April 2025; original singular-account removal, with successful deployment unconfirmed. ^f2
- All four cases are covered by “we banned the accounts associated with the violative activity” (Next steps). As of April 2025; original enforcement assertion, without a total account count. ^f3

## Views

- Anthropic expects model-orchestrated influence networks to become more common, reasoning from the influence-as-a-service case and growing agentic capability. This is a forecast rather than an observed post-ban return. ^v1

## Summary

The four examples concern influence-as-a-service, processing exposed camera credentials, recruitment fraud and a novice malware developer. The main report describes developers' own analysis and safeguards finding misuse, including a research-intelligence safety net for activity ordinary scaled controls missed. It does not identify a separate initial detector for each case.

The influence operation's many social-media personas and engagement figures describe downstream infrastructure, not the number of Claude customers suspended. The camera case has a singular account endpoint; the remaining cases use unnumbered accounts. Three examples explicitly lack confirmation of successful real-world deployment, limiting inference from requests to actual harm.

## Key numbers

- Four case groupings; one explicitly singular camera account; no report-wide banned-account total (f2–f3).
- The supplement's more than100 social personas are not Claude ban counts.

## Methods and limits

Selected provider case histories with classifiers, summarization and analyst review. No activity-start/detection/ban dates, elapsed enforcement interval, false positives, recall, post-suspension monitoring period or other-model migration outcome. The declared safety-net role itself warns against treating standard filters as complete detection.
