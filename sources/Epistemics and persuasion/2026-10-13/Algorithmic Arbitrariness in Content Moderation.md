---
type: "source"
kind: "paper"
title: "Algorithmic Arbitrariness in Content Moderation"
author: ["Gomez, Juan Felipe", "Machado, Caio Vieira", "Paes, Lucas Monteiro", "Calmon, Flavio P."]
issued: 2024-02-26
publisher: "arXiv"
link: "http://arxiv.org/abs/2402.16979"
doi: "10.48550/arXiv.2402.16979"
arxiv: "2402.16979"
accessed: "2026-10-13"
tier: 2
areas: ["Epistemics and persuasion","AI policy and governance"]
topics: ["Automated content moderation and harm labelling","Moderation labels, disagreement and benchmark validity"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Algorithmic Arbitrariness in Content Moderation

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read main text; appendices and code not independently audited. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Interdisciplinary academic preprint. Controlled demonstration in selected classifiers; human-rights framing extends beyond what benchmark predictions establish.

## Facts

- The ToxiGen experiment fine-tunes a fixed architecture 40 times while changing random seeds affecting head initialization and data shuffling. "random seed" (Section 4, Competing Models, footnote 4). As of 2024-02-26; original account of this work's design, text, or analysis. [Source checked](https://arxiv.org/html/2402.16979v1). ^f1
- Models can disagree on samples for which the sampled human annotators agree unanimously. "human annotators unanimously agree" (Introduction and Section 5.3). As of 2024-02-26; original account of this work's design, text, or analysis. [Source checked](https://arxiv.org/html/2402.16979v1). ^f2

## Views

- Gomez and colleagues interpret seed-dependent decisions as procedural and expression-rights violations. Treat as normative/legal argument, not adjudicated law or measured real-world harm. ^v1

- Dot reader assessment: require stability checks across training runs alongside accuracy and subgroup error rates. More models can reveal more any-pair disagreement. ^v2

## Summary

Gomez and colleagues study predictive multiplicity in toxicity classifiers: models with similar aggregate performance can disagree on which individual statements should be moderated. Their controlled comparison holds architectures and datasets fixed while changing training seeds, which affect classifier-head initialization and data ordering. The analysis concerns selected RoBERTa-based models and binary toxicity benchmarks, rather than current frontier moderation deployments.

The paper distinguishes any-pair arbitrariness from average pairwise disagreement. A sample is arbitrary under its definition when at least two retained models disagree; this can increase as more plausible models are examined. The reported ToxiGen figures of 34.2% arbitrariness and 8.3% pairwise disagreement therefore describe different quantities and should not be substituted for one another.

Model disagreement also occurs on statements for which the sampled human annotators unanimously agree. This supports the claim that training variation can introduce instability beyond observed annotator disagreement. It does not establish universal human consensus or that a real platform would take the same action.

The authors interpret arbitrary decisions through procedural and expression-rights principles. Those are normative and legal arguments, not adjudicated findings or measurements of actual takedown harm. Contextual platform policy, quotations, user identity, and actual enforcement remain outside what binary benchmark labels alone can establish.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- The ToxiGen experiment fine-tunes a fixed architecture 40 times while changing random seeds affecting head initialization and data shuffling. (Section 4, Competing Models, footnote 4; see Facts).

## Methods and limits

January 2024 model selection covers two RoBERTa-based classifiers, not frontier systems. Binary toxicity benchmarks differ from contextual platform policy and actual takedowns; targeted demographic labels do not identify affected users.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2402.16979v1); checked passages are linked individually in Facts.
- The named bibliographic helper was attempted for 2402.16979 and returned HTTP 429 from export.arxiv.org. Bibliography remains pending; no successful retraction check is claimed.
