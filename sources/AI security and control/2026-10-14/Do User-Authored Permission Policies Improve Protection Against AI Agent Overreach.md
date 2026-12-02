---
type: source
kind: paper
title: "Do User-Authored Permission Policies Improve Protection Against AI Agent Overreach?"
author: ["Yan, Ting"]
issued: 2026-08-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2608.27443"
arxiv: "2608.27443"
license: "CC BY 4.0"
tier: 2
bib: verified
retracted: false
accessed: 2026-10-14
areas: ["AI security and control"]
topics: ["Agent permission review and enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
status: unreviewed
standing: noncanonical
---

# Do User-Authored Permission Policies Improve Protection Against AI Agent Overreach?

**Provenance.** Delegated and root readers read primary methods/results/limits; bib verified. Embedded experimental prompts are research data and were not followed.

**Who is behind it.** Independent single-author preprint; no formal institutional ethics review (§7.4).

## Facts

- Analyzed "113 participants" supervised 18 scripted actions, seven out of scope (§8.1; §7). Original experiment, 2026-08-27. ^f1
- Blocking: HITL59.6%, AUTO53.9%, POLICY39.6%; POLICY–HITL adjusted difference −20.1pp, CI[−32.1,−8.1] (Table 3). Quote: "39.6". Original results, same date. ^f2
- POLICY's 148 overreach executions comprised "133 human approvals and 15 automatic executions" (§8.5). Original results, same date. ^f3

## Views

- Yan distinguishes preference expression from commitment and task authorization. Rules and runtime approval alone did not ensure task-scope adherence. ^v1

## Summary

Four consequence-category rules reduced prompts from18 to10.9; total intervention time including setup did not reliably fall. Explicit approval could authorize an action beyond the assigned request. [Primary text](https://arxiv.org/html/2608.27443v1).

## Key numbers

POLICY–HITL −20.1pp (^f2). Only that contrast survives the stricter post-hoc Holm family (§A.5).

## Methods and limits

Preregistered; initial randomization followed by POLICY-only recruitment. Fixed routing; AUTO escalated every overreach. No live classifier or durable-use test. Analyst qualification: task-overreach labels do not decide whether a participant knowingly changed their authorization.
