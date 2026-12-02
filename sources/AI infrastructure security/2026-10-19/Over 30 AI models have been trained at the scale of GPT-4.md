---
type: source
kind: report
title: "Over 30 AI models have been trained at the scale of GPT-4"
author: ["Rahman, Robi", "Heindrich, Lovis", "Owen, David", "Emberson, Luke"]
publisher: "Epoch AI"
link: "https://epoch.ai/data-insights/models-over-1e25-flop"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Training compute declarations and estimation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
issued: 2025-01-30
license: "Creative Commons Attribution"
status: unreviewed
standing: noncanonical
---

# Over 30 AI models have been trained at the scale of GPT-4

**Provenance.** Read the complete article, dated January 30, 2025 and updated June 6, 2025, plus the underlying HTML validation table to verify row/column alignment. Found through searches for models above the EU threshold. The live embedded database and download have later update dates; historical prose and dynamic rows are kept separate.

**Who is behind it.** Epoch AI researchers identify large models and estimate their training compute. This is a research count, not the Commission's register, a set of notification receipts or an enforcement finding. Scope choices and imputation affect the count; funding is not stated on this article.

## Facts

- Historical prose identifies "33 publicly disclosed models" estimated trained with at least 1e25 FLOP, from 12 developers (opening and Data; as of June 2025). Original research count. "publicly disclosed" refers to the models' existence; their compute may be estimated. It does not mean 33 EU notifications. ^f1
- A further "22 models" were believed below the threshold but could not confidently be ruled out (Data, following inclusion table). Same historical date; original uncertainty/coverage assessment. ^f2
- The authors validate benchmark imputation with leave-one-out tests: "the mean absolute error is a factor of 2.2x (90% CI: 1.1x-5.0x)" (Assumptions, validation table). Same historical analysis; original reported validation, not a 90% interval for every model. ^f3
- The validation table's Llama-3 405B row places "3.8e25" in True compute (FLOP) and "2.6e25" in Estimated compute (FLOP). The DeepSeek-v2 row places "1.0e24" and "4.6e24" respectively (Assumptions, table; checked HTML th/td alignment). Original hold-out estimates compared against the authors' reference quantities. Meta's direct 3.8e25 declaration is independently located in [[The Llama 3 Herd of Models - Data filtering practice]]; DeepSeek-v2's original report was not read this run, so its reference figure is not independently verified here. ^f4
- In the Inflection-2.5 row, Epoch repeats the developer's "40% of the compute of GPT-4", which its GPT-4 estimate would convert to 8.4e24 FLOP. It instead assumes at least the 1e25 reported for Inflection-2 because 2.5 outperforms it (Data, static inclusion-justification table). This is an explicitly different research assumption, not evidence of false reporting; the original Inflection pages returned 404 and were not read. ^f5
- The methodology limits benchmark imputation: "We did not use this approach to estimate compute" (Assumptions). Same historical analysis; original methodological restriction because inference compute changes the relationship. ^f6

## Views

- Epoch describes benchmark imputation as "more speculative than direct calculation from training details" and uses benchmark fits restricted to models at least as compute-efficient as Llama 3 (Assumptions). Its reasoning is that algorithmic progress changes the relation between scores and compute. No claim of independent hardware verification is made. ^v1

## Summary

The article supplies a dated research census near the EU statutory scale, with unusually explicit inclusion justifications and an empirical check on a common outside-estimation method. It searched major developers' releases, broad and China-specific leaderboards, and large popular open-weight models. For poorly documented models it sometimes inferred training compute from benchmark performance; for image/video systems it used more qualitative judgments and available resources. Variants and finetunes were not all counted separately.

Its hold-out table contains a direct comparison useful for a declaration baseline: Llama 3 405B's reference value of 3.8e25 FLOP, also published by Meta, is compared with a 2.6e25 benchmark-based estimate. Other rows show larger errors, including the DeepSeek-v2 reference comparison. The reported mean multiplicative error is 2.2, with a 90% interval of 1.1–5.0 for the validation statistic. This is an estimator-validation exercise with known reference inputs, not an audit of hidden runs or an estimate fixed publicly before the developer disclosed its compute.

The Inflection-2.5 case illustrates an additional uncertainty: Epoch explicitly overrides a simple conversion of a relative developer claim using its own GPT-4 estimate, imposing a floor based on predecessor performance. Neither quantity is a regulator's determination. Public notification status, submitted compute, final realized compute and outside estimates therefore remain separate evidence fields. The 33-model count is historical; the live table contains later revisions and should not silently update that prose.

## Key numbers

- Historical June 2025 count: 33 models from 12 developers, plus 22 uncertain below-threshold candidates (f1–f2).
- Validation mean error factor 2.2, 90% CI 1.1–5.0; Llama reference/estimate 3.8e25/2.6e25 FLOP (f3–f4).

## Methods and limits

Original retrospective review, model selection and benchmark imputation. Confirmed validation table cells in actual HTML, including the Llama-family row span; do not confuse that family hold-out with the individual 405B row. No EU ledger, provider notification copies, private telemetry or fraud findings. Original Inflection pages inaccessible; statement retained only as Epoch's attributed account.
