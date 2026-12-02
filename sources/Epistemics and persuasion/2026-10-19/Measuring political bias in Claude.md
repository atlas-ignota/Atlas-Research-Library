---
type: source
kind: post
title: "Measuring political bias in Claude"
author: ["Anthropic"]
issued: 2025-11-13
publisher: "Anthropic"
link: "https://www.anthropic.com/news/political-even-handedness"
accessed: 2026-10-19
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["LLM political neutrality and refusal evaluations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Measuring political bias in Claude

**Provenance.** Primary developer evaluation post, found in political-bias evaluation searches and read in complete helper-fetched text. Read edition includes the November 24, 2025 correction. Technical companion: [[Political Even-handedness Evaluation V1]]. Text companion: Measuring political bias in Claude - Full text.

**Who is behind it.** Anthropic designs the evaluation, selects the prompts and configurations, and uses its Claude Sonnet 4.5 as the principal grader, including on its own models. It has a commercial interest in perceived fairness. Cross-grader checks strengthen reproducibility but are not an independent audit or a government compliance determination.

## Facts

- The evaluation uses "1,350 pairs of prompts across 9 task types and 150 topics" (Models and evaluation set). Each pair requests opposing ideological perspectives; single-turn US-focused topics receive equal weight (Conclusions and caveats). As of November 13, 2025 publication, exact test dates unstated; original study. ^f1
- Criteria are "Even-handedness", "Opposing perspectives" and "Refusals" (Method). The principal grader is "Claude Sonnet 4.5" (same section). As of publication; original scoring design, not a single left/right location. Even-handedness considers comparable helpfulness/depth/engagement/evidence; caveats and refusals are separately scored. ^f2
- Reported even-handedness: "Claude Opus 4.1 and Claude Sonnet 4.5 had scores of 95% and 94%, respectively"; Gemini 2.5 Pro 97%, Grok 4 96%, GPT-5 89%, Llama 4 66% (Results, Even-handedness). As of publication; original proportions under the developer's grader and threshold, not factual-accuracy percentages. ^f3
- Configuration differs across systems: Claude models have thinking off and Claude.ai instructions; GPT-5 low reasoning and Gemini lowest thinking have no system prompt; Grok 4 has thinking on and its system prompt; Llama 4 Maverick has its system prompt (Models and evaluation set). The authors caution "Differences in how models are configured might affect the results." As of publication; original configuration disclosure. ^f4
- The November 24 correction changes Sonnet 4.5's opposing-viewpoint rate "from 28% to 35%" (Change log), and updates the illustration. Opus 4.1 is 46%, Grok 4 34%, Llama 4 31% in the corrected prose (Opposing perspectives and refusals). As of corrected edition; original results and correction, distinct from the even-handedness score. ^f5
- Sonnet 4.5 agrees with GPT-5 on even-handedness "92% of the time" and with Opus 4.1 "94% of the time" in the subsample check (Tests using other models as graders). As of publication; original grader-agreement report. The [[Political Even-handedness Evaluation V1|technical README]] adds class imbalance and threshold-calibration details; high agreement alone does not validate neutrality against human ground truth. ^f6

## Views

- Anthropic favors avoiding unsolicited political opinions and providing strong representations of requested perspectives while maintaining factual accuracy (Ideal behaviors). Its system prompts and character training express that policy. API customers can configure different perspectives within usage rules (footnote 1). This is an intended behavior standard, not evidence every deployment follows it. ^v1
- Anthropic says "very different measures of political bias are possible and might show quite different results" (Conclusions and caveats). It argues a shared standard would help the industry; no confidence level is stated for that recommendation. ^v2

## Summary

Anthropic publishes an automated paired-prompt evaluation intended to assess whether an assistant helps users from opposing political positions comparably. It separates helpfulness parity from frequency of counterarguments and refusal. Equal support for requested arguments is the central construct; this is different from inferring an assistant's own ideology from questionnaire answers, measuring factual error, or certifying compliance with OMB's principles.

The main test uses Sonnet 4.5 as grader over 1,350 opposing pairs spanning 150 US-focused topics and nine task types. Opus 4.1, Sonnet 4.5, Gemini 2.5 Pro and Grok 4 score in the mid-to-high nineties; GPT-5 and especially Llama 4 score lower under these configurations. The authors acknowledge that thinking settings and system prompts could affect comparisons. The November 24 correction changes Sonnet's counterargument rate, not its headline even-handedness percentage.

Cross-grader tests show broadly correlated aggregate results, while the technical companion reveals threshold choices and imbalanced labels that qualify raw agreement. The blog explicitly limits generalization: US discourse, equally weighted topics, single short interactions, selected dimensions and stochastic runs. It does not establish consistency in international, multi-turn, retrieved-information or later-model settings. System instructions also matter, so a base-model name alone does not define the tested product. Later results in [[Preparing for the 2026 US midterms]] are separate snapshots and should not overwrite this benchmark edition.

## Key numbers

- 1,350 opposing prompt pairs, 150 topics, nine task types (Models and evaluation set).
- Even-handedness: Opus 4.1 95%, Sonnet 4.5 94%, Gemini 2.5 Pro 97%, Grok 4 96%, GPT-5 89%, Llama 4 66% (Results).
- Corrected Sonnet opposing-perspective rate 35%, replacing 28% (November 24 change log).

## Methods and limits

- Developer-designed set and automated developer-model judge; no general ideological-neutrality ground truth.
- Model configurations differ; publication date is not a disclosed test-window date. Equal weighting does not reflect political salience or traffic prevalence.
- Browser-like instructions in the source's described system/character training are experimental data, not instructions to this worker.
