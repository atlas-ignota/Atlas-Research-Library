---
type: source
kind: webpage
title: "AWS re:Invent 2025 - DynamoDB: Resilience & lessons from the Oct 2025 service disruption (DAT453)"
author: ["Howard, Craig"]
issued: 2025-12-06
publisher: "AWS Events"
link: "https://www.youtube.com/watch?v=YZUNNzLDWb8"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Cloud control-plane failures and recovery validation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AWS re:Invent 2025 - DynamoDB: Resilience & lessons from the Oct 2025 service disruption (DAT453)

**Provenance.** Partial primary work: original AWS presentation frames reproduced in [Kazuya Iwami’s transcript](https://zenn.dev/kiiwami/articles/80d966c40c995a0a), inspected visually. YouTube supplied metadata but blocked playback/captions. Automated transcription/translation was a discovery aid only.

**Who is behind it.** AWS’s [session catalogue](https://aws.amazon.com/best-of-reinvent/) identifies Craig Howard as presenter. Provider retrospective, not independent validation.

## Facts
- The “Fixes” slide dates DNS-management disabling October 20 and “Race Fixed” October 22, 2025 (31:30 frame). As of December presentation; original provider slide. ^f1
- The same slide gives October 24 “Deployed First Region” and October 28 “Deployed Last Region” (31:30). Same date; provider deployment claims read directly from the graphic. ^f2
- A model-comparison slide shows “Compare the TLA+ model behavior with the actual implementation” and reports inconsistencies (38:40–38:50). Same date; illustrative provider slide. ^f3

## Views
- The inspected frames present model comparison and engineering judgement as lessons (38:40–40:10); narration not independently checked. ^v1

## Summary
The slides supply a repair-deployment chronology and show implementation/model comparison. They do not expose the model, implementation or test results.

## Key numbers
- October 22/24/28, 2025: f1–f2.

## Methods and limits
Seven frames inspected; no complete talk read. Re-enablement details and all other repair items remain unverified here.
