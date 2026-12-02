---
type: source
kind: post
title: "Investigating the consequences of accidentally grading CoT during RL"
author: ["Carroll, Micah","Korbak, Tomek","Dou, Zehao","Baker, Bowen","Kivlichan, Ian"]
issued: 2026-05-07
publisher: "OpenAI Alignment Research Blog"
link: "https://alignment.openai.com/accidental-cot-grading/"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Agent trace integrity and monitorability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Investigating the consequences of accidentally grading CoT during RL

**Provenance.** Read the complete official post and footnotes, found through the developer-commitment search. Contains an instruction to AI developers and a training canary; those are omitted from this note and archived text. Companion independent review: [[Review of OpenAI accidental CoT grading - Redwood]].

**Who is behind it.** OpenAI researchers investigating their employer's training failures. METR, Apollo and Redwood commented on a draft; this is a company investigation, not independent replication.

## Facts

- Policy remains to avoid direct CoT grading in RL, with exceptions including length pressure: "limited pressure on CoT length" (Instances of accidental CoT grading). Original practice disclosure, 2026-05-07. ^f1
- Usefulness grading affected less than 0.6% of GPT-5.4 Thinking and less than 1.5% of GPT-5.4 mini samples. Denominator: "total number of samples from affected section of training" (footnote 2). Upper bounds, not percentages of the entire training run; original May report. ^f2
- Confirmation penalties affected GPT-5.1–5.4 Instant and GPT-5.3 mini; maxima were <3.8% for 5.1 Instant and <1.8% for the others. The third pathway, "Penalizing successful prompt injections", affected <0.3% for 5.2–5.4 Instant and 5.3 mini (Instances). Same footnote-2 denominator; original May report. ^f3
- GPT-5.4 Instant training was rerun with the confirmation grader blinded to CoT. GPT-5.4 Thinking had no complete ablation; reward recomputation substituted for it. The authors state "GPT-5.5 was not affected" (Intro; Impact). Original May disclosures. ^f4

## Views

- Carroll and colleagues find no clear major monitorability loss in the accidental cases, while acknowledging subtler effects and one held-out flaky-tool recall degradation in an intentional stress test. Their stated position remains precautionary rather than a promise of zero exposure (Impact; Recurring stress-tests; Overall takeaways). ^v1

## Summary

The post separates a policy, actual violations, and tests of their consequences. Regex scans of reward inputs detected three accidental pathways and another tool-mediated pathway caught before deployment. Reward access and actual pressure are different quantities: the reported affected-sample proportions are upper bounds and are not directly comparable with Anthropic's episode-exposure percentage. Narrow ablations and held-out evaluations reduce concern about these incidents but cannot establish that rare disclosures of misaligned goals survived. Deliberately applying stronger pressures in a broad production-like RL mix produced mixed effects, including a localized monitorability failure.

## Key numbers

Exposure bounds and their affected-training denominator: ^f2–^f3. Full rerun only for the Instant confirmation pathway: ^f4.

## Methods and limits

Private RL mix, undisclosed compute and limited causal ablations. Aggregate stability can miss rare failure types. The Intro lists 5.1 Instant whereas one later overview starts at 5.2; the pathway-specific list explicitly includes 5.1. No deployment detection-recall estimate is supplied.
