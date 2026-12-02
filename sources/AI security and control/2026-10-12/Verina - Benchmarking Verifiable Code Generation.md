---
type: source
kind: paper
title: "VERINA: Benchmarking Verifiable Code Generation"
author: ["Ye, Zhe", "Yan, Zhengxu", "He, Jingxuan", "Kasriel, Timothe", "Yang, Kaiyu", "Song, Dawn"]
issued: 2025-05-29
publisher: "arXiv"
link: "https://arxiv.org/abs/2505.23135"
arxiv: "2505.23135"
accessed: 2026-10-12
tier: 1
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Verina: Benchmarking Verifiable Code Generation

**Provenance.** Read [v3 HTML](https://arxiv.org/html/2505.23135v3), March2026 revision, §§3–5. The 2025 preprint and ICLR2026 edition belong here. Full text: Verina - Benchmarking Verifiable Code Generation - Full text.

**Who is behind it.** UC Berkeley/Meta FAIR researchers; experiments conducted outside Meta. NSF/DHS/IBM support disclosed; authors curate the tasks and evaluate models.

## Facts

- Dataset contains "189 manually curated coding tasks" (abstract); evaluation excludes two prompting examples. Original benchmark, v3 March 2026. ^f1
- o3 scored 72.6% code correctness, "52.3% for specification soundness and completeness", and 4.9% proof success in one trial (abstract; §5). Original benchmark results, March 2026 edition. ^f2

## Views

- Ye and colleagues treat the divergent task rates as evidence that verified generation remains difficult; iterative compiler feedback helps proving at additional inference cost (§5). ^v1

## Summary

Separate tasks distinguish code, specification and proof failure. The benchmark uses manually clarified descriptions and existing reference specifications, so it tests preserving supplied behavior. Specification evaluation attempts equivalence proofs, then unit/property tests; test-passing equivalence remains weaker than a proof.

## Key numbers

Table2: median code nine lines, specification four. §1: proof success reached 20.1% after 64 refinement steps.

## Methods and limits

Small, curated tasks; rates are benchmark-task success, not cost shares. Specification failures mix invalid syntax, counterexamples and unresolved proving. No deployment or representative-change trial.
