---
type: "source"
kind: "paper"
title: "CoPE: A Small Language Model for Steerable and Scalable Content Labeling"
author: ["Chakrabarti, Samidh", "Willner, David", "Klyman, Kevin", "Saade, Tiffany", "Capstick, Emily", "Nong, Sabina"]
issued: 2025-12-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2512.18027"
doi: "10.48550/arXiv.2512.18027"
arxiv: "2512.18027"
accessed: "2026-10-13"
license: "CC BY-SA 4.0"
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

# CoPE: A Small Language Model for Steerable and Scalable Content Labeling

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read main text; no independent evaluation. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Developer preprint; lead authors commercialize moderation tools. Design proposal with strong promotional generalization claims. Affiliations: Zentropi, Stanford and Harvard; paper license differs from model OpenRAIL license.

## Facts

- Gemma 2 9B LoRA adapter emits a binary token conditioned on content and policy. "single token" (Section 6). As of 2025-12-19; original. [Source checked](https://arxiv.org/html/2512.18027v1). ^f1
- Internal harassment F1 is .73, lower than the model's other harm areas; Ethos F1 .84 matches GPT-4o. "worse" (Section 6.5). As of 2025-12-19; original. [Source checked](https://arxiv.org/html/2512.18027v1). ^f2

## Views

- Chakrabarti and colleagues argue policy edits can replace repeated model retraining and support community autonomy. Plausible operational benefit; adoption, legitimacy and labor savings remain unmeasured. ^v1

- Dot reader assessment: policy-conditioned held-outs are useful, but shared labeling errors and familiar policy families can survive split-based evaluation. ^v2

## Summary

Chakrabarti and colleagues present CoPE, a Gemma 2 9B model adapted to classify text under a supplied content policy. Training deliberately gives identical content different labels under different policies, encouraging sensitivity to instructions rather than a single fixed harm taxonomy. Policy and content produce a one-token binary judgment. The operational argument is that organizations could change policy documents instead of repeatedly rebuilding classifiers. Evaluation spans internal harm datasets and an external hate-speech benchmark; Ethos F1 is 84 percent, matching GPT-4o, while internal harassment F1 is 73 percent.

The study is a developer evaluation associated with commercial moderation tools. Its training-data workflow checks agreement across policy rephrasings and concentrates manual review on disagreements, but agreement does not independently establish correct labels. Missing test counts, confidence intervals and training ablations limit how confidently the comparisons can be reused. English semantic labeling excludes factual verification and inference of authors' intentions. Systematic fairness audits are absent, and the binary outputs do not currently explain their judgments.

Policy steerability is an implementation capability, not evidence that the policy is legitimate or the resulting moderation reduces harm. Evaluation should separate compliance with a written standard from fairness across communities, factual accuracy, appeal quality and organizational cost. Claimed model-size and inference advantages require end-to-end accounting. Licensing restrictions may express intended use but cannot themselves demonstrate prevention of misuse.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Gemma 2 9B LoRA adapter emits a binary token conditioned on content and policy. (Section 6; see Facts).
- Internal harassment F1 is .73, lower than the model's other harm areas; Ethos F1 .84 matches GPT-4o. (Section 6.5; see Facts).

## Methods and limits

Developer benchmark of policy-conditioned labels; missing fairness audits and limited English semantic tasks constrain claims. Binocular labeling checks agreement across policy rephrasings, manually concentrating on disagreements; agreement is not independent truth. English-only semantic tasks exclude factual verification. Missing test counts, confidence intervals and training ablations limit interpretation. Current outputs lack rationales. Claimed size/cost ratios do not substitute for measured end-to-end economics. Restrictive licenses alone cannot establish misuse prevention.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2512.18027v1); checked passages are linked individually in Facts.
- The named bibliographic helper was attempted for 2512.18027 and returned HTTP 429 from export.arxiv.org. Bibliography remains pending; no successful retraction check is claimed.
