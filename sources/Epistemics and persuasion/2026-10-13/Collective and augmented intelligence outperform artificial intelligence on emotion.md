---
type: "source"
kind: "paper"
title: "Collective and augmented intelligence outperform artificial intelligence on emotion recognition tests"
author: ["Akben, Mustafa","Gude, Vinayaka","Ajjan, Haya"]
issued: "2026-03-24"
publisher: "Scientific Reports"
link: "https://doi.org/10.1038/s41598-026-45331-5"
doi: "10.1038/s41598-026-45331-5"
accessed: "2026-10-13"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0"
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Collective epistemics interventions"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Collective and augmented intelligence outperform artificial intelligence on emotion recognition tests

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read article and methods; supplements/code not audited. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Peer-reviewed secondary-data/model evaluation advocating augmentation. Interpret superiority claims narrowly because aggregation is simulated and instruments have contested construct validity. Affiliations: Elon University.

## Facts

- Evaluation generated one hundred zero-shot GPT-5 mini instances on two forced-choice eye-image tests. "100 instances" (Methods: Participants and procedures). As of 2026-03-24; original. [Source checked](https://www.nature.com/articles/s41598-026-45331-5). ^f1
- Human and GPT-5 mini aggregate MRMET accuracies did not differ significantly; p=.619. "no significant difference" (Findings: RQ2). As of 2026-03-24; original. [Source checked](https://www.nature.com/articles/s41598-026-45331-5). ^f2

## Views

- Akben and colleagues favor preserving independently formed human judgments. Moderate weight for this benchmark’s error complementarity; low weight for claims about real-world emotion inference or institutional deployment. ^v1

## Summary

Akben, Gude and Ajjan compare GPT-5 mini with human response datasets on two forced-choice tests that infer mental states from eye-region photographs. They generate one hundred zero-shot model instances and construct synthetic crowds through resampling and plurality voting. Individual model scores exceed average human performance, but aggregation changes the comparison. Human crowds outperform model crowds on RMET; on MRMET their aggregate accuracies are almost identical, with no significant difference at p=.619. Mixed crowds can improve performance, although the RMET gain over human crowds is small near the ceiling.

These are offline combinations of responses, not interacting teams or observed decisions about people. The studied hybrid uses twenty percent model instances and eighty percent humans; that does not identify an optimal staffing ratio. Public benchmark materials precede the asserted training cutoff, leaving contamination unresolved. Model instances have highly similar response patterns, but shared weights alone do not prove dependence of independently sampled API outputs. Resampling produces precise estimates within the item and participant pools without resolving population or task uncertainty.

It supports testing whether independent human judgments add information to repeated model sampling. Matching benchmark answers does not establish emotion understanding, interpersonal competence or institutional deployment. Evaluation should include the construct being measured and avoid generalizing a task-specific aggregation benefit into universal crowd superiority.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Evaluation generated one hundred zero-shot GPT-5 mini instances on two forced-choice eye-image tests. (Methods: Participants and procedures; see Facts).
- Human and GPT-5 mini aggregate MRMET accuracies did not differ significantly; p=.619. (Findings: RQ2; see Facts).

## Methods and limits

Secondary human data and bootstrap-resampled synthetic crowds; eye-test labels do not validate real-world emotion understanding. Analyst: benchmark success matches fixed answer labels, not people’s actual mental states. Both instruments predate the asserted model cutoff; contamination remains unresolved. Resampling precision is not independent evidence about populations or tasks. Shared weights imply shared error tendencies, but do not alone prove statistical dependence between API draws. Near-ceiling RMET hybrid improvement is tiny.

## Versions and bibliography

- [Draft edition or publisher page](https://www.nature.com/articles/s41598-026-45331-5).
- Publisher version-of-record label: 2026-05-12.
