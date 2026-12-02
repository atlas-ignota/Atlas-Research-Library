---
type: "source"
kind: "paper"
title: "Towards Automating Scientific Review with Google's Paper Assistant Tool"
author: ["Jayaram, Rajesh","Tyler, Drew","Woodruff, David","Cortes, Corinna","Matias, Yossi","Mirrokni, Vahab","Cohen-Addad, Vincent"]
issued: "2026-06-26"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.28277"
arxiv: "2606.28277"
accessed: "2026-10-15"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI-assisted peer review and scientific judgment"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Towards Automating Scientific Review with Google’s Paper Assistant Tool

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** All authors Google Research; David Woodruff also Carnegie Mellon University. Google tool developers evaluate own tool.

## Facts

- Filtered SPOT evaluation contains 26 papers with 29 errors . Source text: "26 papers with 29 errors" (§2.1). source edition 2026-06-26; original documented statement; checked 2026-10-15. ^c2i-20261015-055-f1
- Reported recall rises from 55.2% zero-shot to 89.7% PAT; authors say results are not directly comparable to original SPOT because grading differs . Source text: "not directly comparable" (§2.1/Table2). source edition 2026-06-26; original documented statement; checked 2026-10-15. ^c2i-20261015-055-f2

## Views

Authors propose progressively stronger roles from author assistance through fully automated review. Selected known-error recall is not general verification or reviewer-hours savings. ^c2i-20261015-055-v1

## Summary

Reported recall increases by 34.5 percentage points, not 34% relative. Known-error recall establishes neither critique precision nor the false-alarm rate on clean papers. Search-enabled review of already corrected/retracted papers also needs contamination controls before extrapolating prospective discovery.

ICML numbers differ from the linked official retrospective: paper reports 733 respondents and 90.7% very/mostly helpful; retrospective reports 869 and 73.3%. No reconciliation provided. Theory-gap and new-experiment percentages concern eligible respondent subsets, not every submission.

Library note: separate recall, critique verification cost, actual research improvements, and publication authority; opt-in satisfaction does not establish net scientific productivity.

## Key numbers

- Filtered SPOT evaluation contains 26 papers with 29 errors . (§2.1).
- Reported recall rises from 55.2% zero-shot to 89.7% PAT; authors say results are not directly comparable to original SPOT because grading differs . (§2.1/Table2).

## Methods and limits

Dot reading record: Read full main HTML/tables; figure, code and underlying papers uninspected. Google-authored developer preprint; promotes review automation.

Importer check of two quoted Facts blocks and source identity. Retained assessment/methods prose outside checked facts remains draft material unless separately mentioned in this audit.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read full main HTML/tables; figure, code and underlying papers uninspected. Google-authored developer preprint; promotes review automation.

## Versions and access

- https://arxiv.org/html/2606.28277v1
