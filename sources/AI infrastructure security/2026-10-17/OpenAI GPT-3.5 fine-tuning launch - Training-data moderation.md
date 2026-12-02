---
type: "source"
kind: "webpage"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Hosted model safeguards and divided provider control"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "GPT-3.5 Turbo fine-tuning and API updates"
author: ["Peng, Andrew","Wu, Michael","Allard, John","Kilpatrick, Logan","Heidel, Steven"]
issued: "2023-08-22"
publisher: "OpenAI"
link: "https://openai.com/index/gpt-3-5-turbo-fine-tuning-and-api-updates/"
tier: 2
---

# GPT-3.5 Turbo fine-tuning and API updates

**Provenance.** Historical provider announcement, opened and read in the browser after official search. The full-text helper returned HTTP 403; no full text was made. Date and title come from the page.

**Who is behind it.** OpenAI product announcement: first-party knowledge with launch-marketing incentives. No independent safety evaluation is supplied.

## Facts

- **Announced input screening:** training data passes through "our Moderation API and a GPT‑4 powered moderation system" (Safety). As of 2023-08-22; original provider statement. The stated purpose is detecting unsafe training data inconsistent with OpenAI's safety standards. No rejection threshold or measured evasion rate is given. ^f1

## Views

- OpenAI presents this screening as preserving the default model's safety through customization (Safety); this is a protective claim, without a fine-tuning attack benchmark or confidence interval. ^v1

## Summary

The launch announcement identifies two layers of training-data review for GPT-3.5 Turbo: the public moderation system and a GPT-4-powered system. It supplies an important historical baseline for comparison with Qi and colleagues' contemporaneous outside tests. It does not establish the current classifier architecture, a guarantee that all unsafe files are rejected, or a post-training deployment test. The latter is separately documented in the current supervised-fine-tuning guide.

## Key numbers

- No safeguard efficacy or false-positive numbers reported in the Safety section.

## Methods and limits

Historical provider statement; helper blocked. The launch's task-performance claims are not evidence of safeguard robustness and were not retained here.
