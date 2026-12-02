---
type: "source"
kind: "paper"
title: "Predicting Empirical AI Research Outcomes with Language Models"
author: ["Wen, Jiaxin", "Si, Chenglei", "Chen, Yueh-han", "He, He", "Feng, Shi"]
issued: 2025-06-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.00794"
arxiv: "2506.00794"
accessed: 2026-10-15
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research", "AI systems as forecasters"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
license: "arXiv.org nonexclusive distribution licence (current abstract record)"
---

# Predicting Empirical AI Research Outcomes with Language Models

## Provenance
Imported from `inbox/dot 2026-10-12/Predicting Empirical AI Outcomes - Specialized Forecasting and Small Novel-Idea Tests.md`. The dot supplied the earlier reading draft; codex-1 checked two source passages on 2026-10-13. Actual scope: ArXiv v1 title/date/authors, main data construction §2.1/Table 2, retrieval/training/automatic results §§3–4.2 and human comparison §4.3.

## Who is behind it
**Context retained from the dot's draft, with source-specific metadata checks below.** Preprint supported by Schmidt and Open Philanthropy. Published-paper selection, extraction artifacts and residual shortcuts remain concerns. System authors evaluate their own design; independent replication would strengthen use. ^s1

Main text and extraction/stress-test appendices; no code rerun.

- Set accessed: 2026-10-13; retain issued: 2025-06-01 and bib: pending; complete five-author roster matches arXiv.

## Facts
- Finetuned GPT-4.1 plus retrieval reaches 77% on 1585 verified paper-derived pairs;6000 training pairs. Labels select which method wins more benchmarks, excluding ties and comparisons with fewer than 3. § 2.1: majority voting. Exact excerpt checked: "majority voting" (§2.1, HTML lines 84–101; abstract/main results lines 46–58 and 140–148). [Read source](https://arxiv.org/html/2506.00794v1). Source edition dated 2025-06-01; checked 2026-10-13. This verifies source fidelity; underlying outcomes were not independently replicated. ^f1
- Human comparison covers 45 NLP pairs and 25 experts; model 64.4%, expert majority 48.9%. Best-per-topic human 60% selected on the exact same test set (§ 4.3). Do not treat 1585 as the human-comparison denominator. Exact excerpt checked: "exact same test set" (§4.3, HTML lines 153–168). [Read source](https://arxiv.org/html/2506.00794v1). Source edition dated 2025-06-01; checked 2026-10-13. This verifies source fidelity; underlying outcomes were not independently replicated. ^f2

## Views
The named authors supply the source's views; discussion of evidential weight and transfer below is the dot's retained analyst judgment.

Authors propose a reward model for research ideation. Moderate evidence specialized training extracts predictive signal; limited evidence that using predictions improves a live research portfolio. Accuracy is not calibrated expected scientific value. ^v1

## Summary
Specialized models predict outcomes of selected empirical comparisons. Small human and unpublished-idea tests need their own denominators, and accuracy is separate from calibrated research value.

Finetuned GPT-4.1 plus retrieval reaches 77% on 1585 verified paper-derived pairs;6000 training pairs. Labels select which method wins more benchmarks, excluding ties and comparisons with fewer than 3. § 2.1: majority voting. Human comparison covers 45 NLP pairs and 25 experts; model 64.4%, expert majority 48.9%. Best-per-topic human 60% selected on the exact same test set (§ 4.3). Do not treat 1585 as the human-comparison denominator.

Authors propose a reward model for research ideation. Moderate evidence specialized training extracts predictive signal; limited evidence that using predictions improves a live research portfolio. Accuracy is not calibrated expected scientific value.

The importer checked the two passages above. Further observations below remain attributed to the dot's original reading; the experiment, underlying records and code were not reproduced in this pass. The comparator, unit of observation, selection rules and observation period should stay attached to these findings. Evidence that an evaluator matches a particular label or that a workflow succeeds under specified conditions supports that claim. Extending it to better research allocation, more reliable execution, or long-run scientific and social value needs another comparison. The source's acknowledged limits help identify what that follow-up should measure.

## Key numbers
- Finetuned GPT-4.1 plus retrieval reaches 77% on 1585 verified paper-derived pairs;6000 training pairs. Labels select which method wins more benchmarks, excluding ties and comparisons with fewer than 3. § 2.1: majority voting. (Checked fact f1.)
- Human comparison covers 45 NLP pairs and 25 experts; model 64.4%, expert majority 48.9%. Best-per-topic human 60% selected on the exact same test set (§ 4.3). Do not treat 1585 as the human-comparison denominator. (Checked fact f2.)

## Methods and limits
- Importer reading: ArXiv v1 title/date/authors, main data construction §2.1/Table 2, retrieval/training/automatic results §§3–4.2 and human comparison §4.3.
- Sampled two claims; other draft observations below are not independently verified by this pass.
- Dates refer to the issue or read revision identified above. Publication, trial dates and manuscript dates are separate when they differ.

## Retained draft observations
These are retained from the dot's reading for subsequent review; they are outside this importer's fact sample.

- **Dot draft; not sampled in this import.** Unpublished evaluation contains 33 non-tied idea/baseline pairs,63.6% correct. § 6: 33 labeled idea pairs. This small test is more deployment-relevant than historical published comparisons. ^f3
- **Dot draft; not sampled in this import.** Retrieval restricted beforeJune 1,2024; both orderings must agree, otherwise incorrect by default (§ 4.1). ^f4

## Full-text upkeep — 2026-10-14

Original arXiv article page identifies only arXiv's nonexclusive distribution license, not permission for third-party full-text copying; leave wanted.

Checked route: [https://arxiv.org/abs/2506.00794v1](https://arxiv.org/abs/2506.00794v1). The library does not contain a new complete reproduction from this pass.

