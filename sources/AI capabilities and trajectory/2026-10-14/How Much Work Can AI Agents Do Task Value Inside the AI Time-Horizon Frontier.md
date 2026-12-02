---
type: "source"
kind: "paper"
title: "How Much Work Can AI Agents Do? Task Value Inside the AI Time-Horizon Frontier"
author: ["Harris, Tom"]
issued: 2026
publisher: "Elsevier BV"
link: "http://dx.doi.org/10.2139/ssrn.7570818"
doi: "10.2139/ssrn.7570818"
accessed: "2026-10-14"
tier: 1
areas: ["AI capabilities and trajectory"]
topics: ["AI and R&D productivity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How Much Work Can AI Agents Do? Task Value Inside the AI Time-Horizon Frontier

## Provenance

Imported from `dot 2026-10-14/Task Value Inside AI Time Horizons - Cross-Domain Extrapolation Is the Key Assumption.md`; [checked edition](https://tommharris.github.io/ai_task_value.pdf): Live author manuscript marked October2026;35 physical PDF pages; differs from earlier draft's table/page numbering. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Entire inherited draft; downloaded PDF abstract/introduction,§§ 2.1–2.5 measurement,§§ 3.1–3.4 results,Table 1 caption/entries and§ 5 limitations read. Appendices/figures/code not comprehensively verified.

## Who is behind it

Verified manuscript title identifies Tom Harris, London School of Economics, preliminary draft. Acknowledges Jaravel/Lashkari/Park comments. Funding/no-interests statements inherited from SSRN were not rechecked and should not be asserted here.

## Facts

- Durations are available directly for 2,814 tasks, covering 26%of the wage bill; remaining durations are imputed across 18,796 tasks. These are model estimates of delegated fragments. Source wording: "2,814 tasks". (§ 2.2 printed p4;§ 2.3 pp 4–5). As of 2026-10; Original integration/imputation of Anthropic Economic Index and O*NET/OEWS; underlying duration estimates not independently validated. [Original work](https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/release_2026_06_26/data_documentation.md). ^f1

- The live manuscript estimates 40%expected wage-value success for Opus 4.6 and 46%for Mythos Preview; its 40–51%bootstrap interval excludes structural transfer uncertainty. Source wording: "sampling uncertainty only". (§ 3.1 printed p6;Table 1p8). As of 2026-10; Original cross-domain extrapolation of METR curves, not observed economy-wide task completion. [Original work](https://metr.org/time-horizons/). ^f2

## Views

Harris, Tom: A wage-weighted task capability measure can supply a more capability-based input to macroeconomic AI scenarios than usage alone. Explicitly conditional on out-of-domain transfer and task definitions. ^v1

## Summary

Inspected source: Harris maps METR success curves onto occupational tasks, using model-generated duration estimates from the Anthropic Economic Index and wage weights from employment statistics. Most durations are imputed. The live manuscript reports expected task-value success rather than a count of jobs eliminated, and separately describes occupational coverage and observed use. Its bootstrap interval covers sampling variation, while the limitations emphasize mismatched task units and transfer from software to other domains. Stricter acceptance and checking-time scenarios reduce the result. Inherited draft analysis, retained as analyst inference: This is a useful sensitivity framework and scenario input, not a demonstration of profitable economy-wide automation. Equal duration does not guarantee equal difficulty or reliability across domains. Delegated fragments differ from complete employer responsibilities, and checking, coordination and organizational redesign can remain substantial. A narrow statistical interval should not conceal these structural assumptions. Strategy use should retain both the within-range model and less reliable frontier checkpoint, and compare strict acceptance standards before turning task-value potential into a forecast of employment change. Audit implication: The live author PDF has materially different table and section numbering from the inherited draft, so its results should be cited to this inspected edition. The central structural test remains whether measured software-duration success curves describe other occupational deliverables. Better within-domain uncertainty does not settle that transfer, even when the aggregate bootstrap interval is narrow.

## Key numbers

- 2,814 direct-durationtasks/26%wagebill and 18,796 total:§ 2.2–2.3p4,f1.
- 40%Opus 4.6/46%Mythos and 40–51%bootstrap interval:§ 3.1p6/Table 1p8,f2.

## Methods and limits

- Out-of-domain duration-based extrapolation, model-estimated fragment durations, extensive imputation, scope exclusions and wage aggregation; no direct employer-task completion trial.

## Source check

- Live author edition differs materially from inherited table/page citations: results now Table 1,p8; limitations§ 5 pp 13–14. Do not preserve Table 3 or§ 5.5p19 from earlier edition.
- DOI helper verifies title/author/year 2026 but not exact October 1/7/10 dates. Preserve exact old dates only as inherited unverified history.
- Browser download failed; fetch-source recovered readable PDF/text.
- Root checked the original PDF linearization /N35 and35 page objects: physical page count is35; a trailing extraction separator is not a36th page.
- Original inputs checked in follow-up: [Anthropic June26,2026 documentation](https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/release_2026_06_26/data_documentation.md) describes April-May observations and human-time estimates; [O*NET archive](https://www.onetcenter.org/db_releases.html) identifies version30.2, February2026; [BLS OEWS](https://www.bls.gov/oes/) supplies the May2025 employment/wage route. These checks do not reproduce task counts or imputation.
- Original [METR methodology](https://metr.org/time-horizons/) and [analysis README](https://github.com/METR/eval-analysis-public) were read. Harris uses files updated May8,2026; the live methodology page is newer. [Raw YAML](https://metr.org/assets/benchmark_results_1_1.yaml) was linked but not read because the browser refused its content type. No fit was rerun.
- A follow-up reader inspected the actual title/notice pages with layout-preserving extraction and searched for personal-use, no-redistribution and confidentiality notices; no explicit restriction was found. Detailed limits are in the importer original-links audit.
