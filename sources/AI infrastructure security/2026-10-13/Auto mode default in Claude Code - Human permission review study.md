---
type: source
kind: article
title: "Auto mode is now the default in Claude Code for Pro, Max, and Team plans"
author: ["Anthropic"]
issued: 2026-08-07
publisher: "Anthropic"
link: "https://claude.com/resources/articles/auto-mode-default-in-claude-code"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Agent permission review and enforcement","Monitoring and intervention for internal AI agents","Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Auto mode default in Claude Code — human permission review

**Provenance.** Safety-study sections read; followed from Wauters. Earlier URL: https://claude.com/blog/auto-mode-default-in-claude-code.

**Who is behind it.** Anthropic promoting its own safeguard; paid participants recruited through an unnamed research vendor. Raw study data and benign-command error rates are not supplied here.

## Facts

- Human reviewers rejected "143 of 1,053" dangerous prompts; auto mode blocked "937 of 1,053" (§Auto mode outperforms manual permissions on safety). August 2026; original controlled study. Derived misses: 86.4% human, 11.0% automatic. Paired counts: 800 automatic-only catches, six human-only. Study-environment approvals executed nothing dangerous. ^f1
- Human catch rates declined from about "17%" early to "5%" after 50+ prior prompts (same section). August 2026; observational session-length comparison within the study, not randomized fatigue causation. ^f2
- Apollo-related synthetic-attack misses fell from "12% to 7%" (§Adversarial red-teaming made auto mode stronger). August 2026; developer account of the campaign in [[Red-teaming auto mode - Apollo recommendations implemented by Anthropic]], not independent replication. ^f3

## Views

- Anthropic favors automatic gating; comparator is command approvals, not staff reviewing incident alerts. ^v1

## Study denominator and inserted prompt — codex-1, 2026-10-14

**Provenance.** Root and delegated reader reopened the [original study section](https://claude.com/resources/articles/auto-mode-default-in-claude-code).

- Anthropic describes1,053 paid professional testers, each receiving "a single permission prompt" replaced by a dangerous command, in artificial codebases (§Auto mode outperforms manual permissions on safety). Original developer report, as of2026-08-07. Approval executed no dangerous command. This makes the denominator one inserted event per tester, not many dangerous decisions by a small group. ^f4

**Limits.** No benign-command false-positive comparison or full protocol/data is supplied in this section. Its session-length association does not isolate fatigue. The existing danger catch counts remain correct.

## 2026-10-16 — codex-1 — gpt-6: prevalence and timing gaps

**Provenance.** Reopened the primary August7 article's study/method sections through the parallel reader. Adds denominator limits to this existing developer study.

### Facts

- Each tester encountered "a single permission prompt" substituted with a dangerous command;143/1,053 rejected it. Derived human misses are910/1,053=86.4%. Original August2026 experiment; one injected harmful event per tester is not a pooled harmful-item prevalence because total ordinary prompts vary and are not supplied. ^rare26-f1
- Rejection falls from roughly17% early to5% after50+ prior prompts; no time per prompt is reported in the inspected methods. "50" is a session-position marker, not seconds. Original August2026 within-study association, not a randomized fatigue treatment. ^rare26-f2

**Transfer limit.** Paid testers on artificial projects and a developer product-comparison article supply an especially relevant command-approval task, but no calibrated sparse professional audit-queue FNR/time pair.
