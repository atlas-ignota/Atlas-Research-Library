---
type: "source"
kind: "post"
title: "A post-mortem of the malicious event-stream backdoor"
author: ["Grander, Danny","Tal, Liran"]
issued: "2018-12-06"
publisher: "Snyk Blog"
link: "https://snyk.io/blog/a-post-mortem-of-the-malicious-event-stream-backdoor/"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Supplier backdoors and post-incident integrity reforms"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# A post-mortem of the malicious event-stream backdoor

**Provenance.** Security firm’s reconstruction from GitHub, npm and cached records. The current page’s navigation contains text aimed at AI readers; that navigation is excluded from this note and preserved text.

**Who is behind it.** Snyk’s researchers maintained a vulnerability database and received incident submissions. The article advocates support for maintainers and markets Snyk services; its impact rhetoric exceeds the precision of its victim data.

## Facts

- The malicious dependency update is dated October 5: "October 5, 2018: a new minor version flatmap-stream@0.1.1 was released" (Chain of Events; as of 2018-10-05; original reporting). ^f1

- An explicit suspicious-dependency issue predates the widely shared disclosure: "November 19, 2018: NewEraCracker opened an issue against event-stream" (Chain of Events; as of 2018-11-19; original reporting). ^f2

- FallingSnow raised injection concerns November 20: "November 20, 2018: FallingSnow suspects it’s an injection attack." (Chain of Events; as of 2018-11-20; original reporting). ^f3

- Registry removal is dated November 26: "November 26, 2018: flatmap-stream package got removed from npm." (Chain of Events; as of 2018-11-26; original reporting). ^f4

- The dependency count excludes scoped packages: "3931 other packages (excluding scoped packages)." (What is the event-stream package?; as of 2018-12-06; original reporting). ^f5

## Views

- Grander and Tal argue that supporting maintainers would reduce opportunities for social-engineering takeovers. This is a causal judgment from one incident rather than measured evidence of funding’s preventive effect. ^v1

## Summary

Snyk reconstructs the long interval between introducing a legitimate dependency and swapping in its malicious version. A clean major release of the parent did not protect consumers pinned to earlier compatible ranges. On its dates, malware publication October 5 precedes the November 19 explicit suspicion by 45 days, FallingSnow’s November 20 issue by 46 days, and npm removal November 26 by 52 days. These are date-resolution calculations. The October 29 deprecation warning is an earlier symptom, not an identified malware report.

This timeline is corroborated by the original issue API records read this session: NewEraCracker’s issue #115 opened November 19 13:34:56 UTC; FallingSnow’s #116 opened November 20 21:26:01 UTC. Those issues do not establish when npm privately first learned of the malicious package. Snyk’s ordinary-download and dependent-package totals describe reach; its language about millions of executions must not be converted into wallet compromises. Neither registry-token revocation nor last downstream infection is timestamped. The original npm report is the stronger direct source for the registry’s actions.

## Key numbers

October 5→November 19:45 days; →November 20:46 days; →November 26:52 days. 3, 931 dependent packages excludes scoped packages; not infected organizations.

## Methods and limits

Retrospective public-record reconstruction, independently checked issue creation dates. The prose initially compresses benign and malicious phases; use its detailed chain of events.
