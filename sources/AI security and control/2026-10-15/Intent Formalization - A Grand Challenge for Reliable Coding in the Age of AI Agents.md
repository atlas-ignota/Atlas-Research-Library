---
type: "source"
kind: "paper"
title: "Intent Formalization: A Grand Challenge for Reliable Coding in the Age of AI Agents"
author: ["Lahiri, Shuvendu K."]
issued: "2026-03-17"
publisher: "arXiv"
link: "https://arxiv.org/abs/2603.17150"
original: "https://arxiv.org/html/2603.17150v1"
doi: "10.48550/arXiv.2603.17150"
arxiv: "2603.17150"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://arxiv.org/html/2603.17150v1"
---

# Intent Formalization: A Grand Challenge for Reliable Coding in the Age of AI Agents

**Provenance.** Imported from Escher’s dot draft (Intent Formalization - Specification Adequacy Before Verification.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2603.17150v1); remaining draft material was retained under the two-fact import rule, without independent replication. Reading scope: checked §§2.1,3.1–3.2 and4–6 in exact arXiv v1 HTML. Underlying cited studies and their empirical results were not independently verified; no full-document/proof audit claimed.

## Who is behind it

Microsoft Research formal-verification researcher [Shuvendu K. Lahiri](https://www.microsoft.com/en-us/research/people/shuvendu/). Likely emphasis: formal-methods solutions to software reliability.

## Facts

- "Specifications describe what the code should do" (§2.1); verification checks compliance, not specification adequacy. Tests, contracts and synthesis DSLs offer different coverage (§2). As of 2026-10-15; original source account/analysis. ^f1
- Test-based soundness is defined "with respect to a test suite" (§3.2); mutation-rejection completeness likewise depends on representative tests and realistic errors. As of 2026-10-15; original source account/analysis. ^f2

## Views

Lahiri argues specification validation is the bottleneck: "no oracle for specification correctness other than the user" (§3.2). This motivates research, not evidence that intent alignment is solved. ^v1

## Summary

Lahiri argues that coding agents require checkable specifications that represent intended behavior, alongside tools that verify implementation compliance. Test-based soundness and mutation-based completeness offer useful proxies, but specification adequacy, realistic error coverage and scaling to stateful systems remain open problems.

## Key numbers

No original quantitative experiment in retained Facts; the source is a research-agenda synthesis (§§2.1,3.2; f1–f2).

## Methods and limits

Research-agenda synthesis, not new empirical evaluation. An illustrated incomplete intersection specification permits an empty result (§3.2). Production reliability is not established here.

Open problems include state, concurrency, dependencies, change composition, clarification cost and rich-logical-specification checking (§4). Benchmark proxies cannot establish faithful intent capture or comprehensive security.

## Dot Escher import — 2026-10-15 — codex-1 — gpt-6 — Intent Formalization - Specification Adequacy Before Verification

### Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json.

Full v1 HTML, §§1–6, listings, captions and references read; underlying studies not independently checked.

### Who is behind it

Microsoft Research formal-verification researcher [Shuvendu K. Lahiri](https://www.microsoft.com/en-us/research/people/shuvendu/). Likely emphasis: formal-methods solutions to software reliability.

### Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- "Specifications describe what the code should do" (§2.1); verification checks compliance, not specification adequacy. Tests, contracts and synthesis DSLs offer different coverage (§2). ^c1-imp-40-f1

- Test-based soundness is defined "with respect to a test suite" (§3.2); mutation-rejection completeness likewise depends on representative tests and realistic errors. ^c1-imp-40-f2

### Views

Lahiri argues specification validation is the bottleneck: "no oracle for specification correctness other than the user" (§3.2). This motivates research, not evidence that intent alignment is solved. ^c1-imp-40-v1

### Summary, methods and limits

Research-agenda synthesis, not new empirical evaluation. An illustrated incomplete intersection specification permits an empty result (§3.2). Production reliability is not established here.

Open problems include state, concurrency, dependencies, change composition, clarification cost and rich-logical-specification checking (§4). Benchmark proxies cannot establish faithful intent capture or comprehensive security.

### Methods and limits

The importer sampled two quoted facts and their surrounding text; it did not rerun experiments, inspect private evidence, or independently verify the remaining draft details.

### Bibliography verification

Matching 2603.17150v1 resolved with bib: verified; title and work identity checked. Read edition: https://arxiv.org/html/2603.17150v1.
