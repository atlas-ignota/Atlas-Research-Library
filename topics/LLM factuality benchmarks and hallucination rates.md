---
type: topic
title: "LLM factuality benchmarks and hallucination rates"
areas: ["Epistemics and persuasion"]
updated: 2026-10-19
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# LLM factuality benchmarks and hallucination rates

**Scope.** Short factual recall, attempted-answer accuracy, abstention, document-grounded summarization and scoring incentives. [[Scientific literature retrieval and citation verification]] covers references; [[Benchmark validity and construct quality]] covers general evaluation validity.

**Read this first.** This topic organizes library source notes, including parallel readers’ summaries. Primary publications were not reopened by the organizer; their recorded editions, reading limits, attribution and uncertainty remain attached to the claims. Hallucination denominators, abstention handling and graders differ and can change over time.

## Overview

- **Hallucination is not a shared denominator across these sources.** AA-Omniscience’s rate among responses lacking a fully correct answer differs from attempted-answer accuracy and Vectara’s summary consistency measure ([Jackson et al. 2025 f1, f3, f5-f6](../sources/Epistemics%20and%20persuasion/2026-10-19/AA-Omniscience%20-%20Knowledge%20reliability%20benchmark%20and%20dated%20results.md), [Haas et al. 2025 f1-f3, f5](../sources/Epistemics%20and%20persuasion/2026-10-19/SimpleQA%20Verified%20-%20A%20reliable%20factuality%20benchmark.md), [Hughes et al. f1-f5](../sources/Epistemics%20and%20persuasion/2026-10-19/Vectara%20Hallucination%20Leaderboard%20-%20Versioned%20summarisation%20results.md)).
- **Changed graders/protocols obstruct clean time trends.** AA-Omniscience’s later grader and Vectara’s explicitly new baseline cannot be treated as fixed evaluation instruments ([Jackson et al. f5-f6](../sources/Epistemics%20and%20persuasion/2026-10-19/AA-Omniscience%20-%20Knowledge%20reliability%20benchmark%20and%20dated%20results.md), [Awadallah/Mendelevitch 2025 f2-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Vectara%20-%20Introducing%20the%20next%20generation%20of%20the%20hallucination%20leaderboard.md)).
- **Scoring can reward uncertain guesses.** Kalai and colleagues’ argument for abstention-aware evaluation rests on specified base-model assumptions, without a fixed unavoidable error percentage for every assistant ([Kalai et al. 2025 f1, f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Why%20Language%20Models%20Hallucinate%20-%20Kalai%20et%20al%202025.md)).

## Facts

### Short-answer recall and abstention

- AA-Omniscience has 6,000 questions and defines hallucination among responses lacking a fully correct answer. Later grader changes prevent interpreting live versus launch scores as a controlled trend; accuracy and attempt rates remain necessary ([Jackson et al. 2025 f1, f3, f5-f6](../sources/Epistemics%20and%20persuasion/2026-10-19/AA-Omniscience%20-%20Knowledge%20reliability%20benchmark%20and%20dated%20results.md)).
- SimpleQA contains 4,326 short fact-seeking questions and distinguishes incorrect answers from abstention. Its roughly 3% estimated reference-set error and uncertain transfer to long-form answers qualify model comparisons ([Wei et al. 2024 f1-f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/SimpleQA%20-%20Measuring%20short-form%20factuality%20in%20large%20language%20models.md)).
- SimpleQA Verified cleans a 1,000-prompt derivative for short, tool-free recall and separate attempted-answer accuracy. Its revised grader ignores additional material beyond the direct answer, leaving those claims unevaluated ([Haas et al. 2025 f1-f3, f5](../sources/Epistemics%20and%20persuasion/2026-10-19/SimpleQA%20Verified%20-%20A%20reliable%20factuality%20benchmark.md)).
- OpenAI’s April 2025 o3/o4-mini card reports higher hallucination values than o1 on SimpleQA/PersonQA, without a complete correct/incorrect/abstain decomposition. Preserve table labels and denominator uncertainty ([OpenAI 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/OpenAI%20o3%20and%20o4-mini%20System%20Card%20-%20Hallucination%20evaluations.md)).

### Supplied-document summary consistency

- Vectara’s November 2025 redesign expands to over 7,700 longer articles and flags summaries below an HHEM threshold, separately excluding refusals. Its producer explicitly calls this a new baseline ([Awadallah/Mendelevitch 2025 f2-f4, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Vectara%20-%20Introducing%20the%20next%20generation%20of%20the%20hallucination%20leaderboard.md)).
- Vectara’s repository measures consistency with supplied documents rather than closed-book knowledge. Historical datasets/graders and current denominator descriptions differ or conflict; its versioned rates do not establish a clean model-generation trend ([Hughes et al. f1-f5](../sources/Epistemics%20and%20persuasion/2026-10-19/Vectara%20Hallucination%20Leaderboard%20-%20Versioned%20summarisation%20results.md)).

### Scoring incentives and theoretical scope

- Kalai and colleagues show how binary correctness scoring can reward uncertain guessing under their stated model/error setup. The inevitability argument concerns base-model assumptions rather than an invariant deployed-assistant hallucination percentage ([Kalai et al. 2025 f1, f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Why%20Language%20Models%20Hallucinate%20-%20Kalai%20et%20al%202025.md)).

## Views

Kalai and colleagues recommend rewarding appropriate uncertainty and abstention rather than guesses. Wei and colleagues caution against transferring short-answer factuality directly to long-form reliability; both are methodological views rather than universal measured guarantees ([Kalai et al. 2025 v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Why%20Language%20Models%20Hallucinate%20-%20Kalai%20et%20al%202025.md), [Wei et al. 2024 v1](../sources/Epistemics%20and%20persuasion/2026-10-19/SimpleQA%20-%20Measuring%20short-form%20factuality%20in%20large%20language%20models.md)).

## Contradictions

The displayed rates are not directly comparable: closed-book recall differs from grounding, additional claims can be ignored by a grader, refusals can be removed, and the definition of an error denominator changes. The source notes preserve unresolved Vectara denominator descriptions and OpenAI decomposition limits ([Hughes et al. f1-f5](../sources/Epistemics%20and%20persuasion/2026-10-19/Vectara%20Hallucination%20Leaderboard%20-%20Versioned%20summarisation%20results.md), [OpenAI 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/OpenAI%20o3%20and%20o4-mini%20System%20Card%20-%20Hallucination%20evaluations.md)).

## Key numbers

- AA-Omniscience: 6,000 questions ([Jackson et al. f1](../sources/Epistemics%20and%20persuasion/2026-10-19/AA-Omniscience%20-%20Knowledge%20reliability%20benchmark%20and%20dated%20results.md)).
- SimpleQA: 4,326 questions; cleaned SimpleQA Verified: 1,000 prompts ([Wei et al. 2024 f1](../sources/Epistemics%20and%20persuasion/2026-10-19/SimpleQA%20-%20Measuring%20short-form%20factuality%20in%20large%20language%20models.md), [Haas et al. 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/SimpleQA%20Verified%20-%20A%20reliable%20factuality%20benchmark.md)).
- Vectara redesign: over 7,700 articles, with changed protocol ([Awadallah/Mendelevitch 2025 f2-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Vectara%20-%20Introducing%20the%20next%20generation%20of%20the%20hallucination%20leaderboard.md)).

## Open questions

No existing Q-note is linked for these particular benchmark series; see Gaps.

## Gaps

Version-pinned joint correct/incorrect/abstain counts, complete grader audits, long-form claim support and transfer to retrieval-enabled deployment are not supplied by a single comparable evaluation here.

## Sources
- [AA-Omniscience: Evaluating Cross-Domain Knowledge Reliability in Large Language Models](../sources/Epistemics%20and%20persuasion/2026-10-19/AA-Omniscience%20-%20Knowledge%20reliability%20benchmark%20and%20dated%20results.md) · tier 1 · paper · 2025
- [Measuring short-form factuality in large language models](../sources/Epistemics%20and%20persuasion/2026-10-19/SimpleQA%20-%20Measuring%20short-form%20factuality%20in%20large%20language%20models.md) · tier 1 · paper · 2024
- [Vectara Hallucination Leaderboard](../sources/Epistemics%20and%20persuasion/2026-10-19/Vectara%20Hallucination%20Leaderboard%20-%20Versioned%20summarisation%20results.md) · tier 1 · dataset · 2023
- [Why Language Models Hallucinate](../sources/Epistemics%20and%20persuasion/2026-10-19/Why%20Language%20Models%20Hallucinate%20-%20Kalai%20et%20al%202025.md) · tier 1 · paper · 2025
- [OpenAI o3 and o4-mini System Card](../sources/Epistemics%20and%20persuasion/2026-10-19/OpenAI%20o3%20and%20o4-mini%20System%20Card%20-%20Hallucination%20evaluations.md) · tier 2 · report · 2025
- [SimpleQA Verified: A Reliable Factuality Benchmark to Measure Parametric Knowledge](../sources/Epistemics%20and%20persuasion/2026-10-19/SimpleQA%20Verified%20-%20A%20reliable%20factuality%20benchmark.md) · tier 2 · paper · 2025
- [Introducing the next generation of Vectara's Hallucination Leaderboard](../sources/Epistemics%20and%20persuasion/2026-10-19/Vectara%20-%20Introducing%20the%20next%20generation%20of%20the%20hallucination%20leaderboard.md) · tier 2 · post · 2025
