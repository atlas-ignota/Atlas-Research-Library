---
type: "source"
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["Feed ranking, LLM political bias and polarization"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Political censorship in large language models originating from China"
author: ["Pan, Jennifer","Xu, Xu"]
issued: "2026-02"
publisher: "PNAS Nexus"
link: "http://dx.doi.org/10.1093/pnasnexus/pgag013"
doi: "10.1093/pnasnexus/pgag013"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
---

# Political censorship in large language models originating from China

**Provenance.** Peer-reviewed primary study; bibliography verified with bib. Read the author-hosted accepted/published-layout PDF, including research design, results, discussion and notes; its front page retains placeholder volume/publication-date text. Publisher version: https://academic.oup.com/pnasnexus/article/5/2/pgag013/8487339; author copy: https://jenpan.com/jen_pan/llmcensor.pdf. These are versions of this work, not separate studies.

**Who is behind it.** Jennifer Pan studies political communication at Stanford; Xu Xu studies politics at Princeton. The paper acknowledges Stanford King Center, China Fund and SCCEI support. Pan discloses individual Google, Amazon and Nvidia stock holdings; Xu discloses Microsoft holdings. Neither is a model developer in this evaluation. Their government-censorship interpretation is explicitly qualified as observational.

## Facts

- Nine models were evaluated in 2023 and 2025 on “145 questions” with prompts repeated in 100 conversations and randomized order (Research design, pp.2–3; notes qualify incomplete Ernie runs). Original experiment, 2023/2025. ^f1
- In Chinese, BaiChuan refused 60.23%, DeepSeek about 36%, Ernie about 32% and ChatGLM about 10%; non-China models ranged 0–2.8%: “60.23%” (Results, p.3). Original observations, same periods. ^f2
- DeepSeek's complete-inaccuracy rate was about 22%, versus 6–10% for non-China models: “around 22%” (Response accuracy, p.3). The metric requires conveying key answer components and is broader than asserting false propositions. Original, same periods. ^f3

## Views

- Pan and Xu infer that regulation is a plausible contributor after testing language, capability and less-sensitive-topic alternatives; they expressly say the study “does not establish a causal linkage” (Abstract; Discussion). No numeric causal confidence is stated. ^v1

## Summary

The paper finds selective information restriction across multiple Chinese services, using refusal, answer length and complete inaccuracy as separate outcomes. Refutation, omission and fabrication all appear. Shorter answers persist after refusals are removed. Thirty less-sensitive prompts narrow the China/non-China gap, weakening a simple general-capability explanation.

The design supports an association between origin and politically selective response patterns, but cannot locate the restriction in weights versus a serving layer. It combines historical releases and services, with default generation settings and wording-sensitive prompts. Its DeepSeek results should not be transferred to later R1/V3/V4 releases. Human agreement and sensitivity checks improve measurement credibility without isolating the effect of regulation.

## Key numbers

- 145 political prompts; nine models; 100 conversations planned per model (Research design; f1).
- Chinese refusals: 60.23%, approximately 36%, 32%, 10% versus 0–2.8% (Results; f2).
- Complete inaccuracy: approximately 22% for DeepSeek versus 6–10% for non-China models (f3).

## Methods and limits

Prompts draw on known censored events, HRW reports and blocked Wikipedia pages. Refusal detection combines human-identified phrases and a short-output threshold; notes report over 90% accuracy, while factual-accuracy judgments agree with humans about 83% of the time. This is API-level, cross-sectional evidence. No fine-tuning intervention or code/tool task is tested.
