---
type: source
kind: post
title: "When Your AI Agent Runs Away: 204 PRs, $900 Wasted, and the 3-Layer Fix"
author: ["Agius, Alexandre"]
issued: 2026-05-09
publisher: "Alexandre Agius"
link: "https://www.agiusalexandre.com/blog/2026-05-09-when-your-ai-agent-runs-away/"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Agent execution budgets and costs"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# When Your AI Agent Runs Away: 204 PRs, $900 Wasted, and the 3-Layer Fix

**Provenance.** Firsthand engineering account, found by following a research-source link; read incident, architecture and repair sections.

**Who is behind it.** AWS Solutions Architect's personal project; the site explicitly says his views do not represent AWS. Logs and billing records were not independently inspected.

## Facts

- The account reports "204 PRs" and "509 consecutive failed builds" over twelve hours starting April 25, 2026 (What Happened). Original self-report. ^f1
- Reported inference cost is "approximately $700–900 in Bedrock tokens" (The Cost of Learning). Original estimate; retain the range alongside the $900 headline. ^f2
- Existing output/retry safeguards were "prompt-only" (Root Cause). Original explanation; no configured provider billing-cap failure is demonstrated. ^f3
- The replacement design lists a "$10/app/day" cost cap (Layer 2 table, row checked). As of 2026-05-09; original repair claim, not an independently tested result. ^f4

## Views

- Agius advocates persistent atomic counters and external gates over model self-discipline. ^v1

## Summary

A five-minute scheduler repeatedly started stateless invocations, resetting session-local accounting. Fixes fed further failed builds. The proposed repair combines a switch, output/cost counters and monitoring; its SSM error behavior explicitly fails open.

## Methods and limits

Illustrative incident, without spend-to-budget-alert timing. Monetary repair accounting is not validated against invoices.

## Full-text availability
Unavailable: plain "All rights reserved" and no reuse licence: footer says "ALL RIGHTS RESERVED".
