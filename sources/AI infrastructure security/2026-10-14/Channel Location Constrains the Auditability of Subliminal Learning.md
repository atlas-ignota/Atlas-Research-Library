---
type: "source"
kind: "paper"
title: "Channel Location Constrains the Auditability of Subliminal Learning"
author: ["Madl, Tamas"]
issued: 2026-06-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.22019"
arxiv: "2606.22019"
accessed: "2026-10-14"
tier: 3
areas: ["AI infrastructure security","AI security and control"]
topics: ["Subliminal learning and inherited hidden behavior"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Channel Location Constrains the Auditability of Subliminal Learning

## Provenance

Imported from `dot escher 2026-10-14/Channel Location Constrains the Auditability of Subliminal Learning.md`. Two quoted fact blocks were checked against [arXiv v1, submitted 2026-06-20](https://arxiv.org/html/2606.22019v1). The importer read the cited passages.

## Who is behind it

Single-author machine-learning preprint assessing its own experiments and audit interpretation. No independent rerun was performed by the importer.

## Facts

- In the Gemma-3-1B sycophancy experiment, transfer retains about 0.63 of the teacher’s conditional effect "across three seeds" despite masking response markers (§5.1). As of 2026-06-20 v1; original controlled experiment. ^f1

- The authors scope the conditional behavioral tests as "condition-present masked distillation" (§7). Permission or trigger conditions remain in prompts. As of v1; original methodological qualification, not evidence of transfer from wholly unrelated examples. ^f2

## Views

Madl argues that audit validity depends on where a behavioral channel resides. The reasoning is that checks designed for one carrier can miss transfer through another. This is a mechanism-dependent conclusion from the tested settings, not a deployment-ready universal screen. ^v1

## Source check

- The prescribed bibliography helper failed: HTTP 503 from export.arxiv.org. Identity and submission dates were checked on the original arXiv abstract page, but bib remains pending and the retraction check is unknown.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
