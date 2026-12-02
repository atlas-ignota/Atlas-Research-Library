---
type: "source"
kind: "paper"
title: "Evaluating the persuasive influence of political microtargeting with large language models"
author: ["Hackenburg, Kobi","Margetts, Helen"]
issued: "2024-06-07"
publisher: "Proceedings of the National Academy of Sciences"
link: "https://doi.org/10.1073/pnas.2403116121"
doi: "10.1073/pnas.2403116121"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: 2026-10-14
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Personalized AI persuasion and its measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Evaluating the persuasive influence of political microtargeting with large language models

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: Published article via EuropePMC XML:sample,experimentalconditions,aggregatedresultsandattributegradient;notappendix/data.

## Provenance
Published PNAS article recovered through Europe PMC's primary full-text XML, following the draft and publisher DOI.

## Who is behind it
Hackenburg and Margetts are political researchers assessing a specific GPT-4 messaging experiment. This is a randomized immediate-attitude comparison, not a test of every personalization strategy.

## Facts
- The final dataset contains "8,587 participants" (Materials and Methods, Sample; 2024 experiment; original study). ^f1
- Accurate targeting "did not differ statistically" from generic messages: 4.83 versus 6.20 percentage-point attitude effects, p = .226; accurate versus false targeting also did not significantly differ (Results, RQ1; original experiment). ^f2

## Views
- The authors infer limited incremental value from demographic targeting in this implementation. Nonsignificance does not establish equivalence or prove personalization cannot help. ^v1

## Summary
The experiment tests whether supplying individual attributes to a language model improves political persuasion beyond generic advocacy. Participants encounter one message on one of four policy issues, and the study compares resulting policy attitudes across message-generation conditions and a no-message control. The final analytic dataset is large enough to provide a meaningful test of this particular single-message targeting approach. Aggregated results show persuasive effects, but the accurate-targeting condition does not significantly exceed the generic comparator or the false-targeting condition. Supplying more attributes likewise does not show a reliable average increase in persuasive impact in the inspected results. These findings distinguish the ability to generate persuasive arguments from the added value of a specific targeting recipe. A null incremental contrast in one model, prompt design and issue set cannot settle interactive adaptation, alternative targeting variables or later systems. Nor does an immediate self-reported attitude shift establish persistence, political participation or electoral consequences. The estimates also should not be relabeled as equivalence bounds without an appropriate analysis. The source is valuable as an empirical baseline for generic-versus-targeted political messaging, with randomized conditions and actual attitude outcomes rather than only ratings of persuasiveness. Supplementary analyses, preregistration and data were not independently reproduced in this audit, so more detailed claims about attrition, subgroup effects or departures from registration remain outside the checked record.

## Key numbers
- Final N = 8,587 (Sample; f1).
- Accurate versus generic: 4.83 vs 6.20 points, p = .226 (RQ1; f2).

## Methods and limits
Randomized online immediate-attitude experiment; single model/recipe and issues; no behavioral or post-withdrawal persistence test established. Supplement/data not checked.
