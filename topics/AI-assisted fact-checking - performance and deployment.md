---
type: topic
title: "AI-assisted fact-checking: performance and deployment"
aliases: ["AI-assisted fact-checking: performance and deployment"]
areas: ["Epistemics and persuasion"]
updated: 2026-10-20
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# AI-assisted fact-checking: performance and deployment

**Scope.** AI checking against professional references, retrieval and abstention, public social-media use, newsroom assistance and measured belief/sharing effects. [[AI-written Community Notes]] covers note-production systems; [[AI news sourcing and information-ecosystem effects]] covers broader sourcing; Grokipedia sourcing, framing and correction covers the encyclopedia.

**Read this first.** This topic organizes library source notes. Original publications were not reopened in this organizer pass; dates, denominators, attribution and reading limits remain those recorded by the source notes.

## Overview

- **Task labels and retrieval determine what accuracy means.** The early ChatGPT benchmark gives29.96% exact six-label agreement; a newer fifteen-model test reports macro F1 around 0.1–0.3 for standard models. Binary accuracy is a different metric. [Hoes et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Leveraging%20ChatGPT%20for%20Efficient%20Fact-Checking.md), [DeVerna et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/LLMs%20Require%20Curated%20Context%20for%20Reliable%20Political%20Fact-Checking.md).
- **Better references can improve checks without replacing professional investigation.** Quelle/Bovet excludes direct PolitiFact retrieval; the newer curated-context study explicitly uses professional context. [Quelle/Bovet f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20perils%20and%20promises%20of%20fact-checking%20with%20large%20language%20models.md), [DeVerna et al. v1](../sources/Epistemics%20and%20persuasion/2026-10-19/LLMs%20Require%20Curated%20Context%20for%20Reliable%20Political%20Fact-Checking.md).
- **Public requests are observed, but demand is not answer validity.** Grok usage corpora measure requests and overlapping roles rather than correct verdicts. [Renault et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Fact-Checking%20Using%20AI%20-%20Renault%20and%20colleagues.md), [Mei et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Grok%20in%20the%20Wild%20-%20Roles%20and%20Uses%20on%20Social%20Media.md).
- **Workflow adoption and helpful human outcomes require separate evidence.** Full Fact keeps investigation/review with journalists; the headline experiment warns that displaying checks can harm discernment in some conditions. [Full Fact f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/How%20AI%20can%20help%20fact%20checkers%20-%20Full%20Fact.md), [DeVerna et al. v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Fact-checking%20information%20from%20LLMs%20can%20decrease%20headline%20discernment.md).

## Facts

### Benchmarks, references and uncertainty

- Hoes, Altay and Bermeo's revised test contains 21,152 PolitiFact claims from 2007–2022 and 29.96% exact six-label agreement excluding152 refusals. Its earlier12,784-claim version is not an independent replication. [Hoes et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Leveraging%20ChatGPT%20for%20Efficient%20Fact-Checking.md).
- Quelle/Bovet sample3,000 unique PolitiFact checks,500 per original label, and exclude PolitiFact from Google retrieval. Their baseline/tool-use comparison therefore tests a different reference-access regime from direct curated-verdict provision. [Quelle/Bovet f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20perils%20and%20promises%20of%20fact-checking%20with%20large%20language%20models.md).
- Qazi et al.'s read preprint uses 5,000 binary claims in 47 languages from 174 professional publishers and nine LLMs, without external augmentation. Intermediate ratings are excluded; coverage/abstention must accompany selective accuracy. [Qazi et al. f1–f2, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/LLM%20multilingual%20fact-checking%20and%20confidence%20-%20Qazi%20and%20colleagues.md).
- DeVerna et al.'s newer study compares fifteen LLMs on 6,137 common six-label PolitiFact claims, with a 12,275-claim extended set for standard models. Standard macro F1 is around 0.1–0.3; the metric is not percent correct in a binary task. [DeVerna et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/LLMs%20Require%20Curated%20Context%20for%20Reliable%20Political%20Fact-Checking.md).
- Kuznetsova et al. reuse25 pre2021 claims across languages and source conditions, yielding750 public-interface outputs from two chatbots. These are25 underlying stimuli rather than 750 independent factual questions. [Kuznetsova et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/In%20generative%20AI%20we%20trust%20-%20Can%20chatbots%20verify%20political%20information.md).

### Public use and crisis cases

- Renault et al.'s read PDF has 1,555,275 English requests in its2025 corpus and 184,123 in the later10% sample, differing slightly from repository abstract counts. Its453,689 exact @grok-is-this-true messages measure interactions, not unique users or correct checks. [Renault et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Fact-Checking%20Using%20AI%20-%20Renault%20and%20colleagues.md).
- Mei et al. analyze41,735 conversation chains with 142,895 posts, with collection-date wording differing slightly from a figure caption. Their21.7% fact-checking and 51.0% general-information labels overlap. [Mei et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Grok%20in%20the%20Wild%20-%20Roles%20and%20Uses%20on%20Social%20Media.md).
- The Asking Grok study retains 169,137 complete prompt/reply pairs from 452,045 collected posts; retrieval/exclusion and single-intent coding differ from other Grok usage corpora. [Asking Grok f1](../sources/Epistemics%20and%20persuasion/2026-10-19/Asking%20Grok%20-%20AI-Assisted%20Sensemaking%20in%20Social%20Media%20Conversations.md).
- DFRLab collects about 450,000 Grok posts from June 12–15, 2025 and identifies nearly 130,000 conflict references with assisted coding. Its selected video receives 353 requests and 312 responses with inconsistent authenticity/location judgments; these are case findings rather than a representative accuracy estimate. [DFRLab f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Grok%20struggles%20with%20fact-checking%20amid%20Israel-Iran%20war.md).

### Newsroom and public-reader deployments

- Full Fact's February 2025 account says it does not ask LLMs for truth verdicts; journalists investigate, write, review and edit. It reports daily support-tool use by over forty organizations across thirty countries and three languages. [Full Fact f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/How%20AI%20can%20help%20fact%20checkers%20-%20Full%20Fact.md).
- Aos Fatos announces Fátima3.0 public WhatsApp/Telegram access in September 2024 after tests starting November 2023. Generated answers draw only on its own reporting, with corpus updates through the publishing system; no quantified answer-validation result is supplied. [Aos Fatos f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Aos%20Fatos%20launches%20Fatima%203.0%20generative%20chatbot.md).
- IFCN's2026 survey of 2025 activity has 141 organizations in 71 countries,77.5% of signatories. It reports 53.3% AI integration and 27.7% testing without adoption, while that paragraph does not specify a separate response denominator; integration does not necessarily mean autonomous verdicts. [IFCN f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/2025%20State%20of%20the%20Fact-Checkers%20Report%20-%20IFCN.md).

### Human belief and sharing outcomes

- Si and colleagues' five-condition experiment assigned eighty Prolific participants twenty claims each. GPT-3.5 explanations grounded in ten retrieved Wikipedia passages yielded 74% overall human accuracy versus 73% with retrieval, taking 1.01 versus 2.53 minutes per claim. On the subset with wrong AI labels, accuracy with explanations was .35 versus .49 unaided and .54 with retrieval; this conditional harm is distinct from overall performance. Small groups, static adversarial claims and the paper's inconsistent annotation-total arithmetic limit generalization. [Si et al. 2024 f1-f3; v1](../sources/Epistemics%20and%20persuasion/2026-10-20/LLM%20Fact-Checking%20-%20Convincing%20Explanations%20and%20Retrieval%20Limits.md)

- DeVerna et al.'s2024 experiment has 2,159 US participants and forty political headlines, separating belief from sharing-intention groups. On its fixed stimuli, the checker correctly rejects18/20 false headlines but correctly accepts only 3/20 true ones; four true headlines are rejected and thirteen receive unsure responses. Ninety percent is false-headline sensitivity, not overall accuracy. [DeVerna et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Fact-checking%20information%20from%20LLMs%20can%20decrease%20headline%20discernment.md).

## Views

- DeVerna et al. caution that classification accuracy alone cannot establish helpful misinformation interventions. Full Fact favors bounded assistance to professional judgment, while Renault et al. emphasize model ability, access/source design and user attitudes jointly. [DeVerna et al. v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Fact-checking%20information%20from%20LLMs%20can%20decrease%20headline%20discernment.md), [Full Fact v1](../sources/Epistemics%20and%20persuasion/2026-10-19/How%20AI%20can%20help%20fact%20checkers%20-%20Full%20Fact.md), [Renault et al. v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Fact-Checking%20Using%20AI%20-%20Renault%20and%20colleagues.md).

## Contradictions

- Binary versus six-label scoring, answered-case accuracy versus abstention coverage, generic search versus supplied professional verdicts, and selected crisis examples versus representative benchmarks are different tests. [Hoes et al. f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Leveraging%20ChatGPT%20for%20Efficient%20Fact-Checking.md), [Qazi et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/LLM%20multilingual%20fact-checking%20and%20confidence%20-%20Qazi%20and%20colleagues.md), [DeVerna et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/LLMs%20Require%20Curated%20Context%20for%20Reliable%20Political%20Fact-Checking.md).

## Key numbers

Key numbers retain their population, period and status in Facts.

## Open questions

## Gaps

- Independent fresh-claim testing before professional verdicts exist; current live-deployment quality logs; and controlled effects on actual sharing and durable beliefs remain missing. Public use, interface availability and provider adoption counts alone do not settle these.

## Sources

- [Fact-checking information from large language models can decrease headline discernment](../sources/Epistemics%20and%20persuasion/2026-10-19/Fact-checking%20information%20from%20LLMs%20can%20decrease%20headline%20discernment.md) · tier 1 · paper · 2024
- [Fact-Checking Using AI](../sources/Epistemics%20and%20persuasion/2026-10-19/Fact-Checking%20Using%20AI%20-%20Renault%20and%20colleagues.md) · tier 1 · paper · 2026
- [Grok struggles with fact-checking amid Israel-Iran war](../sources/Epistemics%20and%20persuasion/2026-10-19/Grok%20struggles%20with%20fact-checking%20amid%20Israel-Iran%20war.md) · tier 1 · report · 2025
- [Large language models show Dunning-Kruger-like effects in multilingual fact-checking](../sources/Epistemics%20and%20persuasion/2026-10-19/LLM%20multilingual%20fact-checking%20and%20confidence%20-%20Qazi%20and%20colleagues.md) · tier 1 · paper · 2026
- [Large Language Models Require Curated Context for Reliable Political Fact-Checking—Even with Reasoning and Web Search](../sources/Epistemics%20and%20persuasion/2026-10-19/LLMs%20Require%20Curated%20Context%20for%20Reliable%20Political%20Fact-Checking.md) · tier 1 · paper · 2026
- [The perils and promises of fact-checking with large language models](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20perils%20and%20promises%20of%20fact-checking%20with%20large%20language%20models.md) · tier 1 · paper · 2024
- [Large Language Models Help Humans Verify Truthfulness – Except When They Are Convincingly Wrong](../sources/Epistemics%20and%20persuasion/2026-10-20/LLM%20Fact-Checking%20-%20Convincing%20Explanations%20and%20Retrieval%20Limits.md) · tier 1 · paper · 2024

- [2025 State of the Fact-Checkers Report](../sources/Epistemics%20and%20persuasion/2026-10-19/2025%20State%20of%20the%20Fact-Checkers%20Report%20-%20IFCN.md) · tier 2 · report · 2026
- [Aos Fatos lança Fátima 3.0, expansão do chatbot com IA generativa](../sources/Epistemics%20and%20persuasion/2026-10-19/Aos%20Fatos%20launches%20Fatima%203.0%20generative%20chatbot.md) · tier 2 · post · 2024
- [Asking Grok: AI-Assisted Sensemaking in Social Media Conversations](../sources/Epistemics%20and%20persuasion/2026-10-19/Asking%20Grok%20-%20AI-Assisted%20Sensemaking%20in%20Social%20Media%20Conversations.md) · tier 2 · paper · 2026
- [Grok in the Wild: Characterizing the Roles and Uses of Large Language Models on Social Media](../sources/Epistemics%20and%20persuasion/2026-10-19/Grok%20in%20the%20Wild%20-%20Roles%20and%20Uses%20on%20Social%20Media.md) · tier 2 · paper · 2026
- [How AI can help fact checkers](../sources/Epistemics%20and%20persuasion/2026-10-19/How%20AI%20can%20help%20fact%20checkers%20-%20Full%20Fact.md) · tier 2 · post · 2025
- [In generative AI we trust: can chatbots effectively verify political information?](../sources/Epistemics%20and%20persuasion/2026-10-19/In%20generative%20AI%20we%20trust%20-%20Can%20chatbots%20verify%20political%20information.md) · tier 2 · paper · 2024
- [Leveraging ChatGPT for Efficient Fact-Checking](../sources/Epistemics%20and%20persuasion/2026-10-19/Leveraging%20ChatGPT%20for%20Efficient%20Fact-Checking.md) · tier 2 · paper · 2023