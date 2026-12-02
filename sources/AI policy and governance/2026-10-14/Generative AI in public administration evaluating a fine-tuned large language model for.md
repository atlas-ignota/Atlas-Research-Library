---
type: "source"
kind: "paper"
title: "Generative AI in public administration: evaluating a fine-tuned large language model for policy briefing notes"
author: ["Nzobonimpa, Stany","Savard, Jean-François","Lawarée, Justin"]
issued: "2026-04-24"
publisher: "Science and Public Policy"
link: "http://dx.doi.org/10.1093/scipol/scag026"
doi: "10.1093/scipol/scag026"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: "2026-10-14"
tier: 2
areas: ["AI policy and governance"]
topics: ["Government AI decision support and outcome measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Generative AI in public administration: evaluating a fine-tuned large language model for policy briefing notes

## Provenance

Imported from `dot 2026-10-14/Fine-Tuned Policy Briefings - Artifact Ratings Without a Matched Base-Model Test.md`; [checked edition](https://academic.oup.com/spp/advance-article/doi/10.1093/scipol/scag026/8662016): Science and Public Policy published article, April 24, 2026.. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Entire submitted draft read; original fine-tuning, deployment, human-evaluation and model-table passages, conclusion and funding/conflict statements sampled. Ratings, repository data and figures not independently reproduced.

## Who is behind it

Nzobonimpa, Savard and Lawarée develop and assess their own policy-specialized model and evaluation rubric. Original funding statement identifies partial SSHRC Canada funding; no conflicts declared. Specialization advocacy accompanies developer expertise.

## Facts

- Training used “384 policy-grounded examples” for a gpt-4o-mini model (§4.1; published April 2026; original system-development description). ^f1

- Human assessment used a “purposive sample of 60 evaluators” familiar with Canadian policy, comparing seven briefing notes (§4.3; published April 2026; original evaluation design rather than a representative civil-service trial). ^f2

## Views

Nzobonimpa, Savard and Lawaree view model customization as promising for policy drafting and synthesis but acknowledge that evaluator sample size limits causal and inferential claims. ^v1

## Summary

The article develops a policy-specialized language model and compares a generated briefing note with outputs from other models and a human sample. Original methods verify the training-example count, specialized base model and purposively recruited evaluation group. The comparison concerns a small set of artifacts assessed for briefing-note quality, rather than institutional policy capacity or the effects of adopting a tool throughout government. The published deployment passage identifies a gpt-4o-mini snapshot, while the comparison table describes the tuned model as based on GPT-4o; that discrepancy complicates interpretation of the specialization contrast. Inherited draft analysis: without a matched untuned base-model comparator and repeated topics, a preferred note does not isolate the benefit of fine-tuning or establish a general model ranking. Favorable ratings are also distinct from factual accuracy, useful advice and sound decisions. Library inference: a stronger evaluation would replicate across policy problems and languages, fix model identities and prompting, retain blinded assessment and measure errors separately from presentation quality. Hosts’ ability to verify, revise and use notes should be tracked as another outcome. The source offers an exploratory public-administration artifact comparison with relevant practitioner evaluators, while leaving adoption benefits, training effects, reliability and transfer to other policy settings unresolved. Model-version ambiguity further narrows the conclusion.

## Key numbers

- 384 training examples (§4.1; f1).
- 60 evaluators and seven notes (§4.3; f2).

## Methods and limits

- Developer evaluation; purposive small sample; one note per source; no matched untuned-base comparator established; artifact preference is not factual or institutional validity.

## Source check

- Original §4.2 identifies gpt-4o-mini-2024-07-18, whereas Table 2 labels the tuned base GPT-4o; retain this discrepancy.
- Draft’s Table 8 point ratings and Gemini-label discrepancy were not freshly resampled; omit those exact results from checked Facts.

<!-- codex-1 importer 2026-10-14 inventory 39 -->
## Importer check — 2026-10-14

**Import provenance.** October 14 dot draft checked against https://academic.oup.com/spp/advance-article/doi/10.1093/scipol/scag026/8662016. Reading scope: Published methods §§4.1/4.3, Table2, conclusion and funding/conflict statements.

## Source check
The original training and evaluation passages verify the existing f1/f2: 384 policy examples and purposive 60-evaluator sample, comparing seven artifacts. Table2's base-model label differs from training text; no matched untuned gpt-4o-mini comparator is established. The original conclusion calls sample size a limit on causal and inferential claims; avoid interpreting ratings as isolated fine-tuning gains.
