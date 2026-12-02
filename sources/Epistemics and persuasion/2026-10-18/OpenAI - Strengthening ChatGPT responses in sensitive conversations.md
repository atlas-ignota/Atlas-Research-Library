---
type: "source"
kind: "post"
title: "Strengthening ChatGPT’s responses in sensitive conversations"
author: ["OpenAI"]
issued: "2025-10-27"
publisher: "OpenAI"
link: "https://openai.com/index/strengthening-chatgpt-responses-in-sensitive-conversations/"
tier: 1
bib: "page"
archived: "https://web.archive.org/web/20251027182227id_/https://openai.com/index/strengthening-chatgpt-responses-in-sensitive-conversations/"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Observed LLM use, conversational steering and memory", "AI chatbot-associated delusions and clinical safety"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Strengthening ChatGPT’s responses in sensitive conversations

**Provenance.** Original developer announcement, found by the requested October 2025 estimates. Read the official page and footnotes, then recovered the complete original article from an existing October 27, 2025 Internet Archive capture after canonical helper requests returned HTTP 403. The capture timestamp was confirmed through the archive CDX index. Full text: OpenAI - Strengthening ChatGPT responses in sensitive conversations - Full text. Related technical edition: the October addendum recorded in [[OpenAI GPT-5 System Card - sycophancy follow-through]].

**Who is behind it.** OpenAI assesses its own product; external clinicians contributed but this is a company-controlled evaluation.

## Facts

- OpenAI estimated possible psychosis/mania-emergency signals in "0.07%" of weekly active users and 0.01% of messages (§Psychosis). Original production estimate, announced October 27, 2025. ^f1
- It estimated "0.15%" of weekly active users had explicit suicidal planning/intent indicators; 0.05% of messages had explicit **or implicit** ideation/intent (§Self harm). Original estimate, same date; the user and message definitions differ. ^f2
- Its detection discussion identifies a "tradeoff between precision" and recall (footnote 1); categories overlap (footnote 3). Original measurement disclosure, same date. ^f3
- Reported reductions in undesired production responses were 65% for mental-health and suicide categories, 80% for emotional reliance, relative to August 15 GPT-5 (domain sections; footnote 2). Quote: "relative to the version". Original internal comparisons, same date. ^f4
- Announced changes include safer-model routing, breaks, revised behavior guidance and adding emotional-reliance/non-suicidal-emergency release tests (§Introduction/Guiding principles). Quote: "standard set of baseline safety testing". Original company implementation claims, same date. ^f5

- Emotional-attachment signals were estimated in 0.15% of weekly active users and 0.03% of messages (§Emotional reliance), described as "potentially heightened levels". Original estimate, October 27, 2025; this is a separate overlapping category. ^f6
- In clinician-rated challenging conversations, the new model reduced undesired responses 39% versus GPT-4o for mental health ("n=677") and 52% for self-harm/suicide ("n=630") (domain sections). Original selected-response comparisons, same date; these differ from the August-GPT-5 production baseline in f4. ^f7

## Views

- OpenAI warns estimates may change with taxonomies and measurement methods, and adversarial evaluation errors do not represent production traffic (§Measuring low prevalence events). ^v1

## Summary

The source separately reports user signals, message signals and model-response quality. None is an estimate of chatbot-caused illness. The user estimate for suicide requires explicit planning or intent indicators; the message estimate includes implicit as well as explicit ideation or intent. The psychosis/mania measure concerns possible emergency signs, rather than a clinically confirmed disorder. Emotional attachment is another taxonomy, and categories can overlap.

OpenAI describes taxonomies, expert input, post-training, product changes and continued evaluation. Its headline production improvements compare the new GPT-5 update with the August 15 model. Its separate clinician comparisons use GPT-4o, while its deliberately difficult automated evaluations have another sampling frame again. These distinctions prevent treating improved scores as a measured fall in users becoming ill. Precision/recall trade-offs matter particularly when the condition being flagged is rare. The page acknowledges them but does not release enough prevalence-classifier calibration or sampling detail to independently reproduce the reported shares.

## Key numbers

The weekly-user denominators and different message definitions are preserved in f1–f2; do not add overlapping categories.

## Methods and limits

Taxonomy-based detection is not clinical diagnosis. The page does not supply sufficient prevalence-classifier validation, sampling details, confidence intervals or an exact measurement week to independently reproduce these estimates. Rare-event false positives and missed cases can materially affect the result. No causal comparison of exposed and unexposed people is reported.
