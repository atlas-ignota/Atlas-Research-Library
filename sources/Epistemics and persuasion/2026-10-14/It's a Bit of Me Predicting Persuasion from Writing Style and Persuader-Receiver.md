---
type: "source"
kind: "paper"
title: "\"It's a Bit of Me\": Predicting Persuasion from Writing Style and Persuader-Receiver Similarity"
author: ["Minucci, Elena","Stumpf, Simone","Lages, Martin"]
issued: "2026-06-07"
publisher: "Proceedings of the 34th ACM Conference on User Modeling, Adaptation and Personalization"
link: "http://dx.doi.org/10.1145/3774935.3806180"
doi: "10.1145/3774935.3806180"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
accessed: "2026-10-14"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Personalized AI persuasion and its measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# "It's a Bit of Me": Predicting Persuasion from Writing Style and Persuader-Receiver Similarity

## Provenance

Imported from `dot 2026-10-14/Writing Style and Persuasion - Ratings Prediction Does Not Demonstrate Matching Benefits.md`. Two quoted fact blocks were checked against [Published UMAP 2026 proceedings article, pp. 107–116; Glasgow PDF, June 7, 2026 registry publication date.](https://eprints.gla.ac.uk/385574/2/385574.pdf). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

University of Glasgow HCI and psychology researchers; UKRI doctoral-training support disclosed.

## Facts

- Of 239 recruited receivers, the analysis retains 116 receivers, 81 persuaders and 217 statements after a minimum "60 words" requirement; each retained receiver rates 20 statements, giving 2,320 ratings (§3.2.1, printed p. 110). As of June 2026; original sample accounting, not 239 analyzed receivers. ^f1

- The writing-similarity model reports "RMSE = 0.76" (§4.3.1, printed p. 114), compared with .74 for statement linguistic features (§4.1.1, pp. 111–112) and receiver linguistic features (§4.2.1, pp. 113–114). As of June 2026; original model comparison, which does not show uniformly better predictive error for similarity. ^f2

## Views

Attributed to Minucci, Elena; Stumpf, Simone; Lages, Martin. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors suggest writing style may improve personalization beyond demographics/personality. Library inference: message ratings and correlational predictors do not establish benefits from experimentally adapting a message. Randomly presenting existing statements does not randomize their stylistic components. High-dimensional, stepwise-selected models and receiver exclusions limit transfer; cross-validation grouping/nesting was not verified. Single writing prompt and repeated ratings narrow generalizability. Prioritize prospective trials with held-out users/messages and observed outcomes before using these coefficients operationally. ^v1

## Summary

Minucci, Stumpf and Lages investigate whether writing style and similarity between persuader and receiver predict ratings of sustainable-behavior messages. They collect persuasive statements and a writing sample from receivers, extract linguistic features, and compare models based on messages, receivers, personality, demographics and similarity. Receivers rate existing statements rather than receiving messages experimentally rewritten to match their styles.

The analyzed sample is substantially smaller than the recruited receiver sample after text-length filtering. Repeated ratings provide many observations, but the outcome remains perceived persuasiveness, measured with a modified scale that includes stated intentions. The study does not observe behavior or establish a change from a pre-message attitude baseline.

Writing features explain more variance than some demographic and personality specifications. Similarity contributes to model fit, but its predictive advantage is less clear: reported cross-validation error is higher for the writing-similarity model than for models using message or receiver linguistic features alone. The signs of similarity coefficients are mixed, so the results do not support a general rule that closer stylistic matching improves persuasion.

This is an exploratory lead on linguistic profiling, not a demonstrated intervention benefit. The analysis uses high-dimensional features and model selection; validation grouping and nesting were not checked in this audit. A single writing prompt, exclusions and a narrow topic limit generalization. Prospective tests should hold out receivers and messages, randomize actual adaptations and measure consequential outcomes before using these coefficients to guide an AI persuasion system.

## Key numbers

- 239 recruited, 116 retained receivers; 81 persuaders, 217 statements, 60-word minimum, 20 ratings per receiver, 2,320 ratings (f1).
- Similarity RMSE .76 versus message-only .74 and receiver-only .74 (f2).

## Methods and limits

- Observational prediction from linguistic features, stepwise GLM and mixed-effects LASSO, with reported cross-validation.
- Subjective persuasiveness endpoint; no randomized stylistic adaptation; grouped/nested validation not verified.

## Source check

- Outcome is the modified Perceived Persuasiveness Scale, including stated intentions, rather than observed sustainable behavior or pre/post attitude change.
- About 40% of the top similarity coefficients are negative; higher stylistic similarity is not uniformly beneficial. Do not substitute in-sample fit for cross-validated prediction.
