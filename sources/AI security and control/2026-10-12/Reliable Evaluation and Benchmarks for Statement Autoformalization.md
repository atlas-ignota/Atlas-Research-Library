---
type: source
kind: paper
title: "Reliable Evaluation and Benchmarks for Statement Autoformalization"
author: ["Poiroux, Auguste","Weiss, Gail","Kunčak, Viktor","Bosselut, Antoine"]
issued: 2025
publisher: "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing"
link: "https://aclanthology.org/2025.emnlp-main.907/"
doi: "10.18653/v1/2025.emnlp-main.907"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Formal verification effort and specification intent","AI-assisted proof generation and specification validation","Human effort in AI-assisted formal verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Reliable Evaluation and Benchmarks for Statement Autoformalization

**Provenance.** Read [published paper](https://aclanthology.org/anthology-files/pdf/emnlp/2025.emnlp-main.907.pdf), §4.2, Appendices A.2,A.3,A.11; found through semantic-evaluation review. On 2026-10-12 the full-text pass checked f1–f3 against the published PDF (pp. 17947–17969); quotes, numbers and page locations match. Full text: Reliable Evaluation and Benchmarks for Statement Autoformalization - Full text.

**Who is behind it.** EPFL researchers; acknowledgments name Swiss agencies, Sony and Meta evaluation support. Authors evaluate their own metrics.

## Facts

- GPT-4o's 50-sample, type-filtered Self-BLEU-selected test outputs scored "70.1" percent type-checking versus "45.1" percent manually correct (Table9, p.17962). Original experiment, November 2025. ^f1
- Existing Lean4 ProofNet ports contained "118 entries with formalization errors", 31.8% of 371 (§4.2, p.17951). Original audit, 2025; errors in reference translations, not newly elicited software requirements. ^f2
- Annotation required roughly 200 human-hours from a "single annotator" (A.2, p.17958), with repeated passes. Original effort report, 2025. ^f3

## Views

- Poiroux and colleagues favor semantic-equivalence evaluation over type-checking or surface similarity; remaining automated metric errors limit replacement of expert judgment. ^v1

## Summary

The benchmark distinguishes well-formed Lean statements from faithful mathematics. It supplies a useful conditional error denominator, but math translation has an existing statement to preserve. Stakeholder intent discovery is a different task.

## Key numbers

From Table9, calculated here: (70.1−45.1)/70.1 ≈ 35.7% semantically wrong among selected checker-valid GPT-4o outputs. Rounded rates make this approximate; it is not an all-candidates rate.

## Methods and limits

Single-annotator labels; fifty candidates per statement and selection matter. No measured software lifecycle costs.
