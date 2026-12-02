---
type: "source"
kind: "webpage"
title: "strands-decider-E2B-gemma4-v1-2610"
author: ["Strands Agents"]
issued: "2026-10-09"
publisher: "Strands Agents / Hugging Face"
link: "https://huggingface.co/StrandsAgents/strands-decider-E2B-gemma4-v1-2610"
accessed: "2026-10-13"
license: "Apache-2.0 (adapter/head/code, as stated by the model card)"
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Validity of AI behavioural and social evaluations","Explanations and calibrated reliance on AI advice"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# strands-decider-E2B-gemma4-v1-2610

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read primary model card, recipe description, result tables, limitations, provenance and changelog. Did not read evaluation README, raw logs or execute tests; results are developer-reported. Editions/copies: [read copy](https://huggingface.co/StrandsAgents/strands-decider-E2B-gemma4-v1-2610).

**Who is behind it.** Strands Agents developer documentation, mirrored under Amazon's Hugging Face namespace; self-reported evaluations and promotional workflow framing.

## Facts

- Temperature fitted on held-out short classification; card says confidence bands are established only there and should be measured on actual traffic. Exact excerpt: "one temperature per primitive" ([Model card, Limitations](https://huggingface.co/StrandsAgents/strands-decider-E2B-gemma4-v1-2610)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Reported Decision Index predates the E2B attention fix for multi-question yes/no requests; developers say JevBench and internal single-question results are unaffected. Exact excerpt: "a faulty GPU kernel path" ([Model card, Results, immediately after Decision Index table](https://huggingface.co/StrandsAgents/strands-decider-E2B-gemma4-v1-2610)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Strands Agents: small typed decision models can handle routing, selection, triage and checking within agent workflows. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: calibration belongs to a score/outcome distribution and deployed version; it is not a reliability certificate for arbitrary agent decisions. This is an importer inference. ^v2

## Summary

The model card describes a Gemma-based decision model that selects among options, answers yes/no questions and rates ordered scales, using an adapter plus a compact readout head. It averages three training seeds and subsequently calibrates the result. Developers fit one temperature for each decision primitive on held-out short classification tasks. The card reports 180 correct answers among 231 public JevBench tasks, alongside heterogeneous internal results. It separately flags the Decision Index score as predating an attention fix: multi-question yes/no requests used a faulty GPU kernel path. Developers say the reported single-question evaluations are unaffected.

The inferential target is this checkpoint's performance on the stated tasks and serving conditions, rather than universal calibration across an agent workflow. The card itself says confidence bands are established on short classification only, warns that altered questions may not change answers, and identifies weak transfer to different rubrics. Temperature calibration can improve the relationship between scores and outcomes on a particular distribution without making each answer trustworthy. Implementation fixes also change which results describe the model actually served. The inferred upstream revision is another reproducibility limitation. This audit reads the card rather than the older evaluation README or raw logs.

## Key numbers

- Reported Decision Index predates the E2B attention fix for multi-question yes/no requests; developers say JevBench and internal single-question results are unaffected. (Model card, Results, immediately after Decision Index table; see Facts.)

## Methods and limits

Three-seed adapter/head averaging, per-primitive temperature calibration and benchmark/internal classification tests; task and implementation versions constrain interpretation.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read primary model card, recipe description, result tables, limitations, provenance and changelog. Did not read evaluation README, raw logs or execute tests; results are developer-reported. Bibliography comes from the page/draft and primary reader metadata; no identifier-based retraction check was run.

- kind model-card is outside the permitted enum; use webpage or report and describe the model card in Provenance.
- The card Changelog dates first release and a card correction to October 9, 2026; weights did not change in that correction.
- Card also verifies the unsampled base-revision provenance caveat, but this audit did not read evaluation/README.md. Do not retain its asserted reading scope or attribute older README checkpoint figures to this Gemma release.
- The alternate amazon namespace contains the same files, per the card; consolidate as a version/link within one work.
- Repo's Apache-2.0 statement covers its adapter, readout head and code; upstream Gemma base-model license was not checked.
