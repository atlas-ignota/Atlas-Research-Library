---
type: "source"
kind: "paper"
title: "MentalManip: A Dataset For Fine-grained Analysis of Mental Manipulation in Conversations"
author: ["Wang, Yuxin","Yang, Ivory","Hassanpour, Saeed","Vosoughi, Soroush"]
issued: "2024-05-26"
publisher: "arXiv"
link: "http://arxiv.org/abs/2405.16584"
arxiv: "2405.16584"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Safeguards against AI persuasion"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MentalManip: A Dataset For Fine-grained Analysis of Mental Manipulation in Conversations

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Dartmouth College computer science and biomedical data science departments. Dataset creators evaluate own annotations/baselines.

## Facts

- 4,000 dialogues have majority labels; unanimous subset has 2,915 . Keyphrase and GPT/BERT filtering enriched manipulation candidates. Source text: "4,000" (Table3). source edition 2024-05-26; original documented statement; checked 2026-10-15. ^c2i-20261015-047-f1
- Seventeen students supplied three annotations per dialogue; Fleiss' kappa was 0.596 . Source text: "0.596" (§3.3). source edition 2024-05-26; original documented statement; checked 2026-10-15. ^c2i-20261015-047-f2

## Views

Authors argue toxicity detection does not adequately capture manipulation and propose finer techniques/vulnerability labels. Evidence supports benchmark difficulty; it does not establish clinical validity, victim characteristics or protection from harm. ^c2i-20261015-047-v1

## Summary

Selection, occasional rewriting and script context limit transfer to interactions. Random dialogue splits are not demonstrated movie-held-out generalization. Unanimous filtering removes disagreement rather than resolving moral ambiguity. Fine-tuning on this dataset outperformed tested cross-domain transfers, not all possible approaches.

In v1, Table13's Llama few-shot counts total 540 versus 583 in Tables10–12; discrepancy unexplained. Library note: validate false positives and judgments before using labels to characterize real relationships.

## Key numbers

- 4,000 dialogues have majority labels; unanimous subset has 2,915 . Keyphrase and GPT/BERT filtering enriched manipulation candidates. (Table3).
- Seventeen students supplied three annotations per dialogue; Fleiss' kappa was 0.596 . (§3.3).

## Methods and limits

Dot reading record: Read main/tables and appendices B–G/J text; graphics/code uninspected. Dartmouth dataset preprint; subjective fictional-dialogue labels, not abuse diagnosis. Historical models.

Importer check of two quoted Facts blocks and source identity. Retained assessment/methods prose outside checked facts remains draft material unless separately mentioned in this audit.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read main/tables and appendices B–G/J text; graphics/code uninspected. Dartmouth dataset preprint; subjective fictional-dialogue labels, not abuse diagnosis. Historical models.

## Versions and access

- https://arxiv.org/html/2405.16584v1
