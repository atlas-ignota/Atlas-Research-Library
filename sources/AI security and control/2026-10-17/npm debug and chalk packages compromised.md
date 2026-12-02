---
type: "source"
kind: "post"
title: "npm debug and chalk packages compromised"
author: ["Eriksen, Charlie"]
issued: "2025-09-08"
publisher: "Aikido Security"
link: "https://www.aikido.dev/blog/npm-debug-and-chalk-packages-compromised"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Package-registry compromise, removal and residual propagation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# npm debug and chalk packages compromised

**Provenance.** Original detector write-up, read from helper capture; current edition updated March 17, 2026. Primary npm publish timestamps were independently retrieved by the reading subagent and inspected this session.

**Who is behind it.** Aikido’s malware researcher describing its detection feed; commercial product promotion accompanies the analysis.

## Facts

- Aikido’s alert time is 13:16 UTC September 8: "Starting at September 8th, 13:16 UTC" (Opening; as of 2025-09-08; original reporting). ^f1

- Its list comprises 18 popular packages: "These were 18 very popular packages" (Opening; as of 2025-09-08; original reporting). ^f2

- The popularity total is ordinary weekly downloads: "more than 2 billion downloads per week." (Opening package list; as of 2025-09-08; original reporting). ^f3

- The maintainer acknowledged compromise and began cleanup by 15:15 UTC: "he replied at 15:15 UTC that he was aware of being compromised" (Maintainer response; as of 2025-09-08; original reporting). ^f4

- The earliest of Qix’s listed packages was published at 13:12:10.343 UTC: "2025-09-08T13:12:10.343Z" (registry.npmjs.org/ansi-styles, time[6.2.2]; as of 2025-09-08; original npm metadata retrieved 2026-10-17). ^f5

## Views

- Eriksen characterizes the payload as a cryptocurrency interceptor targeting browser activity. Normal Node-only use and a browser-bundled poisoned library have different activation paths; installation volume alone cannot estimate financial losses. ^v1

## Summary

Aikido describes detection of anomalous popular-package releases and code designed to intercept cryptocurrency activity and alter transaction destinations. The attacker obtained a maintainer’s npm account through a convincing impersonation email. Detection at 13:16 UTC was approximately 3 m 50 s after the earliest package in Qix’s primary list, ansi-styles 6.2.2 at 13:12:10.343. This is a cross-source calculation using minute-resolution detector time. Maintainer acknowledgment at 15:15 came roughly 2 h 03 m after that publish, but acknowledgment and beginning cleanup are not complete registry removal.

The reported two-billion weekly downloads are the libraries’ usual aggregate volume, including unaffected versions and repeated automated builds. They are not two billion infected systems. Aikido and Qix each list 18 packages but disagree on one entry: Aikido includes error-ex 1.3.3 while Qix includes color 5.0.1. Their union is 19, so neither 18-entry list is silently treated as the final complete campaign count. Qix’s later direct updates supply an upper bound for registry removal; token-revocation completion and last infection remain unverified.

## Key numbers

13:12:10.343 first listed malicious publish; 13:16 detector alert≈3 m 50 s; 15:15 acknowledgment. 18 source-specific packages;>2 billion usual weekly downloads.

## Methods and limits

Detector narrative and code analysis; exact registry field independently read. Lists are evolving and source-specific; normal download volume is a reach proxy. Original [ansi-styles publication metadata](https://registry.npmjs.org/ansi-styles).
