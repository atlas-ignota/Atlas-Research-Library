---
type: source
kind: paper
title: "Laurel: Unblocking Automated Verification with Large Language Models"
author: ["Mugnier, Eric","Gonzalez, Emmanuel Anaya","Polikarpova, Nadia","Jhala, Ranjit","Zhou, Yuanyuan"]
issued: 2025-04-09
publisher: "Proceedings of the ACM on Programming Languages"
link: "http://dx.doi.org/10.1145/3720499"
doi: "10.1145/3720499"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
oa-url: "https://dl.acm.org/doi/pdf/10.1145/3720499"
oa-version: "publishedVersion"
arxiv: "2405.16792"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Laurel: Unblocking Automated Verification with Large Language Models

## Provenance

Imported from the dot/escher draft `Laurel - Unblocking Automated Verification with Large Language Models.md`. Two fact blocks were independently checked in [retrieved source text](https://arxiv.org/pdf/2405.16792). Earlier reading scope and additional analysis below are inherited and remain unreviewed. Topic gap. Read [arXiv v2](https://arxiv.org/html/2405.16792v2), dataset, evaluation and validity sections. Earlier title: Laurel: Generating Dafny Assertions Using Large Language Models; same work.

## Who is behind it

UC San Diego verification researchers evaluating their own tool. Relevant expertise; no independent reproduction here.

## Facts

- Tasks remove existing assertions; evaluation allows "10 tries" (§6.1). Original experiment, v2 2025-03-03; read 2026-10-14. ^f1

- Best result: "56.6% of lemmas verified overall", versus 51.7% with random examples (§6.4). Original measurement; same dates. ^f2

## Views

- Authors favor localized placeholders and similar examples. Useful bounded repair evidence, not end-to-end verification automation. ^v1

## Summary

Verifier diagnostics localize placeholders; retrieved Dafny examples guide GPT-4o repairs, checked by the verifier.

Distinguish a control design and narrow test result from effective oversight under deployment conditions. Independent checks should follow the complete pathway from evidence collection to decision, intervention, and successful recovery.

## Key numbers

- Tasks remove existing assertions; evaluation allows "10 tries" (§6.1). Original experiment, v2 2025-03-03; read 2026-10-14. (Facts f1)

- Best result: "56.6% of lemmas verified overall", versus 51.7% with random examples (§6.4). Original measurement; same dates. (Facts f2)

## Methods and limits

Three codebases; retained proof context; possible training leakage; no expert-hours study. Iterative prompting receives unequal effective attempts (§6.2).

The relevant adoption hypothesis is proof-maintenance assistance, not requirements creation. A prospective study should assign real maintenance changes to assisted and unassisted engineers, freeze intended requirements, and measure review time, failed attempts, integration costs and later regressions.

Top-level theorem choice and whole-system coverage need separate evaluation endpoints. A local repair can make an existing proof pass while leaving the wrong requirement intact. Existing proof structure is an input resource, not something created by the success rate.

Count time spent on failures, context discovery and review as well as accepted patches. Avoid comparing an assisted workflow with unusually rich repository context against an unassisted baseline denied that context. Separately test whether changes to prompts or retrieval actually transfer across projects.

The small difference between retrieval variants should remain separate from the broader value of repository examples. Neither establishes universal superiority of a retrieval algorithm. These are proposed acceptance tests, not outcomes measured by Laurel.

## Source check

Checked ^f1 and ^f2 on 2026-10-14. Other draft fact blocks were omitted.

## Versions

Published article: DOI 10.1145/3720499. Preprint: [arXiv 2405.16792](https://arxiv.org/abs/2405.16792); the checked copy is v2 dated 2025-03-03. Crossref's reversed Yuanyuan/Zhou name was repaired against the manuscript and arXiv helper.

