---
type: source
kind: post
title: "macOS.Gaslight | Rust Backdoor Turns Prompt Injection on the Analyst, Not the Sandbox"
author: ["Stokes, Phil"]
issued: 2026-06-23
publisher: "SentinelOne"
link: "https://www.sentinelone.com/labs/macos-gaslight-rust-backdoor-turns-prompt-injection-on-the-analyst-not-the-sandbox/"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Prompt injection against security analysis and incident response"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# macOS.Gaslight | Rust Backdoor Turns Prompt Injection on the Analyst, Not the Sandbox

**Provenance.** Original vendor analysis, found through Check Point follow-ups. Page metadata dates publication June 23 and revision August 4, 2026; revised edition read. AI-directed payload omitted.

**Who is behind it.** SentinelLABS researcher; security vendor. DPRK attribution is its assessment.

## Facts
- The sample embeds "38 fabricated “system” messages" in approximately 3.5 KB (Executive Summary). Original static finding, revised August 2026. ^f1
- Runtime configuration was absent: analysis rests on "static examination of the binary and its embedded payloads" (Command & Control). Original methodological statement, August 2026. ^f2

## Views
- SentinelLABS recommends treating sample contents as hostile data and excluding hostile content from model input; effectiveness is not measured. ^v1

## Summary
A Rust macOS implant combines conventional theft/C2 capabilities with fabricated harness failures intended to stop an AI analyst. This is an observed binary, not evidence of successful manipulation of an analyst. The report supplies no model-response experiment or defence trial.

## Key numbers
- 38 messages; payload approximately 3.5 KB (Executive Summary).

## Methods and limits
- Static analysis; sample uploaded May 22, surfaced through XProtect in early June (Introduction). Runtime deployment and injection efficacy remain unverified.
