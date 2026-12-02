---
type: source
kind: report
title: "Incident with Grok Copilot AI Model Provider"
author: ["GitHub"]
issued: 2026-09-03
publisher: "GitHub Status"
link: "https://www.githubstatus.com/incidents/ktdr5t0xwnhp"
accessed: 2026-10-16
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Incident with Grok Copilot AI Model Provider

**Provenance.** Original downstream status history and final account read in fetched text; final report updated September 9. Its shortlink is https://stspg.io/p217h6l54208.

**Who is behind it.** GitHub reports its Copilot service and upstream-provider dependence. Product-specific evidence; no independent customer task-completion data.

## Facts
- Grok 4.5/4.6 errors affected Copilot Chat, VS Code and other Copilot surfaces during 13:22–17:11 UTC September 3 (final report; 14:20 update). "Users encountered elevated error rates, but other models were not affected." As of 2026-09-09; original downstream account. ^f1
- GitHub exposed warnings, coordinated with its supplier and recovered after upstream mitigation: "upstream provider" (final report). As of 2026-09-09; original, not evidence of rerouting. ^f2

## Views
- GitHub describes investigation and supplier coordination, without reporting a tested cross-model fallback result. ^v1

## Reading limits
GitHub's impact interval differs from xAI's communication window; neither should overwrite the other. No automatic switch, switching latency, output-quality comparison or essential-sector survival is measured.

