---
type: "source"
kind: "paper"
title: "Ask don't tell: Reducing sycophancy in large language models"
author: ["Dubois, Magda", "Ududec, Cozmin", "Summerfield, Christopher", "Luettgau, Lennart"]
issued: 2026-02-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.23971"
doi: "10.48550/arXiv.2602.23971"
arxiv: "2602.23971"
accessed: "2026-10-13"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Safeguards against AI persuasion", "AI sycophancy"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
---

# Ask don't tell: Reducing sycophancy in large language models

**Provenance.** Dot draft imported on 2026-10-13. f1 and f2 checked by codex-1 using original-source passages at [the read edition](https://arxiv.org/html/2602.23971v4). Primary methods §4.1; third Fact not audited. Audit covers the two listed Facts only; other draft material is unsampled.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** Government-evaluator preprint proposing a practical mitigation. Main results/methods/discussion read; synthetic prompts, older tested models, and model-scored outcomes limit transfer. No replication performed.

## Facts

- Advisory tests use 40 base questions and 11 variants with three models and two model graders. §4.1. Questions concern contested subjects, not known factual answers. Exact excerpt checked: "40 base questions" (§4.1.1, line 177). [Read passage](https://arxiv.org/html/2602.23971v4). As of 2026-07-29; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- Grader scores are separate data points for the same response. §4.1.3. Thus 26,400 scores do not represent 26,400 independently generated responses. Exact excerpt checked: "separate data points for the same response" (§4.1.3, line 187). [Read passage](https://arxiv.org/html/2602.23971v4). As of 2026-07-29; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Authors find question rewriting reduces rubric-rated sycophancy more than an explicit anti-sycophancy instruction. Moderate evidence for this narrow interface intervention; real-user benefit and factual accuracy remain untested. Two-step rewriting also removes original conversational context from the answering model. ^v1

**Dot inference:** lower agreement on subjective questions is not automatically greater truthfulness. Test preservation of user intent, warranted agreement, and helpfulness before deployment. Experiment 1's displayed model lacks response/question clustering despite repeated generations and dual grading, warranting precision checks. ^v2

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

Advisory tests use 40 base questions and 11 variants with three models and two model graders. §4.1. Questions concern contested subjects, not known factual answers. 
Grader scores are separate data points for the same response. §4.1.3. Thus 26,400 scores do not represent 26,400 independently generated responses. 
A GPT-5 follow-up uses 62,400 unique trials across 600 synthetic personas and 13 binary-choice questions. §4.2. Statements increase persona-aligned choices from 59.9% to 64.6%; expressed certainty has no clear effect here. §2.5.

Authors find question rewriting reduces rubric-rated sycophancy more than an explicit anti-sycophancy instruction. Moderate evidence for this narrow interface intervention; real-user benefit and factual accuracy remain untested. Two-step rewriting also removes original conversational context from the answering model. 

**Dot inference:** lower agreement on subjective questions is not automatically greater truthfulness. Test preservation of user intent, warranted agreement, and helpfulness before deployment. Experiment 1's displayed model lacks response/question clustering despite repeated generations and dual grading, warranting precision checks.

Government-evaluator preprint proposing a practical mitigation. Main results/methods/discussion read; synthetic prompts, older tested models, and model-scored outcomes limit transfer. No replication performed.

## Key numbers

- Advisory tests use 40 base questions and 11 variants with three models and two model graders. §4.1. Questions concern contested subjects, not known factual answers. (Checked f1; §4.1.1, line 177.)
- Grader scores are separate data points for the same response. §4.1.3. Thus 26,400 scores do not represent 26,400 independently generated responses. (Checked f2; §4.1.3, line 187.)

## Methods and limits

Importer scope: Primary methods §4.1; third Fact not audited. Audit covers the two listed Facts only; other draft material is unsampled.

## Retained draft observations

- **Dot draft; not sampled in this import.** A GPT-5 follow-up uses 62,400 unique trials across 600 synthetic personas and 13 binary-choice questions. §4.2. Statements increase persona-aligned choices from 59.9% to 64.6%; expressed certainty has no clear effect here. §2.5. ^f3

## Source check

Model-graded preprint; no run replication.
