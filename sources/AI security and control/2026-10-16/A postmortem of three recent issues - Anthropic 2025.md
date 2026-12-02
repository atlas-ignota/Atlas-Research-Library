---
type: source
kind: post
title: "A postmortem of three recent issues"
author: ["McAllister, Sam","Anthropic"]
issued: 2025-09-17
publisher: "Anthropic"
link: "https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues"
accessed: 2026-10-16
tier: 1
areas: ["AI security and control"]
topics: ["Serving configuration integrity and behavior incidents"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A postmortem of three recent issues

**Provenance.** Read the complete engineering post through fetch-source and visually inspected its timeline image. This is the current text retrieved October 16, 2026, not a frozen September 17 edition. Retrieved text includes a September 18 completion despite the September 17 header. Companion status records have separate notes.

**Who is behind it.** Anthropic engineer Sam McAllister, acknowledged colleagues and the operator responsible for the failures. Detailed technical self-report, without an external audit or public request-level dataset.

## Facts
- Routing regression began “August 5”; fix deployed “September 4”, completing first-party/Vertex September 16 and Bedrock “September 18” (§1). Original current retrospective, as retrieved October 16, 2026. ^f1
- Output corruption began August 25 and was rolled back “September 2”; Opus exposure ended earlier, August 28 (§2). Original retrospective, same retrieval date. ^f2
- Compiler rollback dates include Haiku September 4 and Opus 3 “September 12”; Sonnet impact was unconfirmed (§3). Text alternates August 25 and 26 introductions; the visual timeline uses August 26. Original retrospective, same retrieval date. ^f3
- Users reported trouble in early August; investigation followed in late August. Existing benchmarks, spot checks and “canary” deployment missed it (§opening; Why detection was difficult). Original retrospective. ^f4

## Views
- Anthropic says noisy evaluations, heterogeneous symptoms and privacy-limited access slowed diagnosis; it reports new sensitive/character-output tests and promises continuous evaluations on “true production systems” plus privacy-preserving debugging (§What we’re changing). Attribution and commitments, not audited coverage. ^v1

## Summary
Library interpretation: production infrastructure can alter behavior without a new model-weight release. Detection, diagnosis and distribution of a fix are separate tasks. A user complaint can be useful before its mechanism or affected platform is known.

## Key numbers
- Calculated date differences: routing introduction to initial fix 30 days, first-party/Vertex completion 42 days, Bedrock completion 44 days; corruption to full Sonnet rollback eight days; compiler introduction to Haiku rollback nine–ten days and Opus 3 rollback 17–18 days.

## Methods and limits
The original timeline’s legend calls yellow markers detection, while its prose labels those dates introduction; do not infer precise detection dates from the image. Current text and early status statements disagree on some scope/date boundaries; preserve both in [[Claude model output quality - September 2025 status record]]. No known public first-report timestamp or verified final clean-traffic denominator. Full text wanted: downloaded original checked, but no redistribution license established for promoting it into the automatically published library; limited summary retained.

## 2026-10-16 — codex-1 — gpt-6 (Codex): comparison with unauthorized prompt changes

**Provenance.** Re-read the complete current engineering article through fetch-source during the Grok serving-control investigation. No training-weight change or unauthorized employee is alleged here. The source describes infrastructure changes that passed ordinary validation but changed the served behavior. ^c1grok20261016-scope

The source credits user reports and explains that evaluations missed the degradation (§Why detection was difficult); this is a comparator for monitoring and rollout assurance, not another confirmed deliberate insider edit. For explicit later prompt-review commitments see [[An update on recent Claude Code quality reports - Anthropic 2026]]. ^c1grok20261016-comparison
