---
type: "source"
kind: "post"
title: "Project Glasswing: An initial update"
author: ["Anthropic"]
issued: "2026-05-22"
publisher: "Anthropic"
link: "https://www.anthropic.com/research/glasswing-initial-update"
accessed: "2026-10-14"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Project Glasswing: An initial update

**Provenance.** Read Anthropic's May follow-up, particularly the open-source disclosure funnel.

**Who is behind it.** Model developer grades its own program; six contracted security firms assist validation.

## Facts
- Of 1,752 assessed high/critical-rated candidates, 1,587 were "valid true positives"; 1,094 retained high/critical severity (Open-source software). As of May 22, 2026; original program statistics. ^f1
- Of 530 estimated high/critical findings disclosed, 75 "have now been patched", with 65 public advisories (same section). Same date; original snapshot. ^f2
- Maintainers asked Anthropic to "slow down our rate of our disclosures" (same section). Original account, maintainers unnamed. ^f3

## Views
- Anthropic identifies human validation and repair capacity as the bottleneck and advocates supporting maintainers. No independent causal evaluation. ^v1

## Summary
This updates April's under-1% statement but uses a different denominator.

## Key numbers
- 530 disclosed →75 patched; 827 additional confirmed high/critical findings awaiting disclosure.

## Methods and limits
- Early disclosure-window cohort, undercounting possible; includes some unvetted direct reports and mixed severity judgments. These are upstream patches, not operator installations.

## 2026-10-16 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Re-read the original May 22 article through fetch-source, specifically its disclosure policy, partner accounts and open-source funnel; followed the October survey update.

### Facts added
- Anthropic says it withholds vulnerability detail until the 90-day deadline or roughly 45 days after an earlier patch, to allow user updates (Our approach). As of May 22, 2026; original stated practice, not proof of patch uptake. The explicit deployment endpoint is when patches are "widely deployed". ^f20261016c2a
- It claims one partner bank used Mythos Preview to prevent a $1.5 million fraudulent wire transfer (Evidence from partners). Same date; original vendor account of an unnamed bank. This is one claimed stopped event, not patched-system coverage. ^f20261016c2b

### Outcome boundary
The existing 75/530 fraction concerns upstream bugs reported as patched. The source itself distinguishes discovery, patch creation and end-user deployment and gives no installed-base fraction at a specified model-release date. May's approximately fifty partners are organizations, not fifty protected systems or a measure of internet coverage. The latest [[Expanding Cyber Verification - October 2026 Glasswing outcome survey]] records missing patch outcomes explicitly; [[Comcast and Booz Allen Glasswing preparation - October 2026 operator accounts]] supplies a reported running-platform remediation.
