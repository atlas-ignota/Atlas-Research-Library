---
type: source
kind: webpage
title: "Automation levels in automated investigation and remediation capabilities"
author: ["Microsoft"]
issued: 2026-07-02
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/defender-endpoint/automation-levels"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Automated security actions authority and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Automation levels in automated investigation and remediation capabilities

**Provenance.** Original automation-level guide read, including its 2026 transition notice. Displayed update July 2, 2026 differs from HTML ms.date April 4, 2025; issued here records the visible revision date.

**Who is behind it.** Vendor documentation and advocacy for its own automation defaults; safety assertions are not independent findings.

## Facts

- The notice says from "September 1, 2026" AIR no longer runs as a separate investigation experience or supports manual triggering, while protection-stack capabilities "run automatically" (opening Important notice). Original dated transition statement. ^f1
- The all-folders approval setting says pending actions "time out after seven days", with rejection-equivalent behavior (Levels of automation). Scope-limited alternatives allow automatic action outside protected folders. Original documented setting, subject to transition caveat. Original specification as read October 19, 2026. ^f2
- New Endpoint tenants since August 16, 2020 defaulted to full automation; Defender for Business is preconfigured and "aren't configurable" (opening; Levels of automation). This page describes setting history, not proof that ASR or every protection respects AIR approval. Original specification as read October 19, 2026. ^f3

## Views

- Microsoft calls full automation safe and recommends it for all customers (Important points). No false-positive rate or causal safety evaluation is supplied. ^v1

## Summary

The guide explains approval scopes, defaults and rejection on timeout. Its no-automation setting explicitly leaves other protections possible. Therefore AIR approval settings should not be treated as a universal stop on antivirus or ASR actions. The September notice also prevents presenting the old investigation controls as an unchanged current product experience.

## Methods and limits

Documentation snapshot; no live tenant test of post-transition settings.
