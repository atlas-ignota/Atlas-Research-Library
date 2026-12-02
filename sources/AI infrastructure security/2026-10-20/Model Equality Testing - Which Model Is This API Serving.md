---
type: "source"
kind: "paper"
title: "Model Equality Testing: Which Model Is This API Serving?"
author: ["Gao, Irena","Liang, Percy","Guestrin, Carlos"]
issued: "2024-10-26"
publisher: "arXiv"
link: "https://arxiv.org/abs/2410.20247"
arxiv: "2410.20247"
original: "https://arxiv.org/html/2410.20247v2"
version: "Read v2 dated 2025-04-08; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Model Equality Testing: Which Model Is This API Serving?

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Model Equality Testing - Which Model Is This API Serving.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2410.20247v2); this is a source reading, without experimental replication.

## Who is behind it

Stanford researchers evaluate their own statistical method. Liang discloses co-founding evaluated provider Together AI; work was in his Stanford capacity. Read main methods/results and selected sampling/statistical appendices. Figures/artifacts unverified; no replication. OpenReview gated; arXiv accessible.

## Facts

- A Summer-2024 case study flags 11 of 31 endpoints across nine providers and four Llama models for distributional differences. Exact excerpt: "11 out of 31 endpoints" (Abstract; §1). As of Summer 2024 collection, reported v2 2025-04-08. original endpoint audit ^f1
- The Hamming kernel is a pseudometric; passing the test does not establish all-distribution equality or weight identity. Exact excerpt: "may not separate all distributions" (§3, Hamming MMD). As of 2025-04-08. original method limitation ^f2

## Views

- Authors present statistical equality tests as practical audits of black-box model-serving behavior, with explicit dependence on reference distributions and test power. ^v1

## Summary

The study formalizes testing whether a black-box endpoint samples from the claimed reference model and develops a Hamming-kernel MMD test. Historical Summer-2024 audits flag 11 of 31 Llama endpoints across nine providers (§5). Tests accept either local fp32 or fp16 references, use 25 Wikipedia prompts and additional HumanEval/UltraChat tasks for 8B models, and request temperature 1. Endpoints fail at at least 50% rejection over ten resamples; combined prompt-task tests apply Bonferroni correction. A distributional deviation may reflect serving configuration rather than altered weights. The kernel does not separate all distributions, and composite-null acceptance reduces power. Liang discloses co-founding evaluated provider Together AI, with the work conducted at Stanford.

## Methods and limits

Abstract, §1/§3/§5, B.1 and C.8 passages; no figures/artifacts/replication.

Historical selected endpoints/prompts; matched decoding and prompt templates matter; resampling collected completions is not ten independent endpoint audits; non-rejection is not identity certification.

## Import checks and corrections

- Keep conflict disclosure; avoid claims about current provider conduct.

## Source and versions

- https://arxiv.org/html/2410.20247v2
