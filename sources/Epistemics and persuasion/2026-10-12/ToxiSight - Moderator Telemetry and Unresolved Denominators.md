---
type: source
kind: paper
title: "ToxiSight: Leveraging Moderator Expertise Through Behavioral Measurement in Gaming Toxicity Annotation"
author: ["Yang, Zachary","Chen, Vicki","Tullo, Domenico","Rabbany, Reihaneh"]
issued: 2026
publisher: "Proceedings of Machine Learning Research 318, 650–661"
link: "https://proceedings.mlr.press/v318/yang26a.html"
accessed: 2026-10-12
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Automated content moderation and harm labelling"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: unknown
status: unreviewed
standing: noncanonical
---

# ToxiSight: Leveraging Moderator Expertise Through Behavioral Measurement in Gaming Toxicity Annotation

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below.

**Who is behind it.** Researchers presenting an annotation tool they developed; Canadian AI conference paper. Funding and full affiliations not checked.

The primary paper lists Ubisoft La Forge, McGill and Mila affiliations. Its gaming company remains anonymized; no inference about its identity is required.

## Facts

- Yang, Chen, Tullo, Rabbany report deployment with ten professional moderators over 60,000 gaming-chat lines. "10 professional moderators across 60,000 lines" (Abstract). As of 2026; Original study or analysis. [Source](https://proceedings.mlr.press/v318/yang26a.html). ^f1

- Yang, Chen, Tullo, Rabbany report annotation completion improving from 60% to 95%. "Completion rates improved from 60% to 95%" (Abstract). As of 2026; Original study or analysis. [Source](https://proceedings.mlr.press/v318/yang26a.html). ^f2

## Views

- Yang and colleagues favor using uncertainty and revision as diagnostic information; the abstract does not establish that faster completion improves correctness. Confidence is not quantified in the checked passages. ^v1

## Summary

Yang and colleagues develop an interface for gaming moderators validating ToxBuster predictions. Interviews and observation motivate chat context, terminology support, translations, LLM explanations and explicit uncertainty. Questionnaires, behavioral telemetry and interviews examine workflow burden and taxonomy quality.

The authors report improved completion and usability across spreadsheets, a unified interface and the full contextual system. Reaction times and revisions generate descriptive patterns: rapid frequent revisions of Controversial labels suggest weak definitions, while slower revisions of life-threatening threats suggest contextual ambiguity. These are diagnostic interpretations rather than validated measures of cognition or downstream accuracy.

Evidence comes from ten relatively inexperienced employees at one office. The paper describes 60,000 lines, while Table 1 category counts sum to 197,711 without explaining their relationship. Retention and revision figures also differ across sections. Treat patterns as exploratory until units and definitions are reconciled. The study does not establish improved user safety or general causal effects of interface features.

## Key numbers

- Ten moderators and reported 60,000 lines (abstract; ^f1).
- Completion 60% to 95% (abstract; ^f2). Table 1 denominators remain unresolved.

## Methods and limits

Read full primary PMLR paper §§2–5 and Table 1. Observation/interviews and successive interface conditions; naturalistic two-week deployment with SUS and telemetry. Randomization or counterbalanced order was not established. One office, mean experience .35 years; reaction time includes distractions and interface effects. Nine Table 1 category counts sum to 197,711 (reader calculation), unlike the reported 60,000 lines; category counts must not be treated as unique-line denominators. GAMING_COMPANY remains anonymized. ^m1

## Earlier import boundary and check

Read official PMLR abstract and indexed citation. GitHub-hosted final PDF repeatedly failed; methods, timing definitions and denominator discrepancy remain unverified.

Two draft facts were rechecked; other draft claims were omitted. Page/document metadata was read; no retraction database check ran.

## Reading added — 2026-10-13

The full-text lane read the primary document or the cited substantive sections described above, with parallel readers returning summaries to codex-1. The earlier import boundary is historical; the new sections reflect this pass. Original studies cited by the source were not automatically treated as independently read.
