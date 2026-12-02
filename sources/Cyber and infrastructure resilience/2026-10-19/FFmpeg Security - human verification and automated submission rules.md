---
type: source
kind: webpage
title: "FFmpeg Security"
author: ["FFmpeg"]
publisher: "FFmpeg"
link: "https://ffmpeg.org/security.html"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# FFmpeg Security

**Provenance.** Read live Reporting vulnerabilities policy through fetch-source, plus relevant Big Sleep rows; historical CVE catalogue not reviewed exhaustively. No displayed policy publication date.

**Who is behind it.** Affected project's own reporting rules; an operational policy, not a quantified evaluation.

## Facts
- "Automated submissions are not accepted" (Reporting vulnerabilities). As of October 19, 2026; original live rule following a warning about rising AI-generated false positives. No count or observation period supplied. ^f1
- Reports require human verification, an existing-application reproducer, revision and traces, including "Name(s) or alias(es) of the human reviewer(s) who verified the report" (same section). Same date; original. ^f2
- "LLM-generated patches are not accepted" (same section). Same date; original. A fix is optional; any supplied patch must be complete, human-developed, understood, reviewed and tested. ^f3

## Views
- FFmpeg prioritizes reproducible facts and concise explanations; normal bugs, leaks and non-exploitable undefined behavior should go through ordinary patch channels. ^v1

## Summary
The policy separates security intake, ordinary defects, human-verified discovery and patch authorship.

## Key numbers
- No incoming-report or invalidity denominator.

## Methods and limits
Current policy snapshot; does not establish adoption date, enforcement success or repair duration.
