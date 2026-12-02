---
type: "source"
kind: "paper"
title: "On Randomness in Agentic Evals"
author: ["Bjarnason, Bjarni Haukur", "Silva, André", "Monperrus, Martin"]
issued: 2026-02-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.07150"
doi: "10.48550/arXiv.2602.07150"
arxiv: "2602.07150"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Evaluation statistics and benchmark reviews"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# On Randomness in Agentic Evals

## Provenance

Imported from `dot 2026-10-14/Agentic Evaluation Randomness - Repeated Runs Do Not Resolve Task Selection Uncertainty.md`. Two quoted fact blocks were checked against [arXiv v1 HTML, February 6, 2026.](https://arxiv.org/html/2602.07150v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

The authors and publisher are identified above. Affiliation and funding details were not captured by this quotation sample; no claim of absent conflicts is made.

## Facts

- Ten repetitions per configuration produce single-run score ranges of 2.2–6.0 percentage points; Devstral-2/nano-agent at temperature zero spans 60.6–66.6% with 1.6-point SD (Table 1, "10 independent evals"). As of February 6, 2026 v1; original repetitions on the fixed SWE-Bench-Verified set. ^f1

- Both scaffolds use "append-only conversation contexts", with no truncation, compaction or summarization (§2.1). As of February 6, 2026 v1; original scope restriction excluding workflows that modify memory during execution. ^f2

## Views

Attributed to Bjarnason, Bjarni Haukur; Silva, André; Monperrus, Martin. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Repeated runs and uncertainty reporting are well motivated. Library inference: separate run variability on a fixed benchmark from uncertainty over task selection, contamination and scoring validity. Operational pass@k requires identifying success; pass^k is repeated-success probability, not worst-case safety. Divergence examples do not causally establish how variance scales with horizon. ^v1

## Summary

Bjarnason, Silva, and Monperrus examine variation across repeated agent evaluations using open-weight coding models, two scaffolds and SWE-Bench-Verified. They repeat each configuration ten times, keeping the tasks and configuration fixed. Both scaffolds preserve append-only conversation histories, deliberately excluding context truncation, summarization and compaction so that trajectories and token use remain comparable.

Single-run resolution rates vary by 2.2 to 6.0 percentage points across conditions. For one Devstral-2 and nano-agent configuration at temperature zero, scores range from 60.6% to 66.6%, with a1.6-point standard deviation. This makes small reported capability gains difficult to interpret when each competitor is evaluated once. The authors recommend repeated runs and uncertainty reporting, and illustrate how assumed variance and a desired detectable improvement affect statistical power.

The study establishes nontrivial run variability in the examined coding setups, including nominally deterministic sampling. It does not resolve uncertainty caused by selecting a different benchmark sample, contamination, task validity, scoring errors, or deployment memory management. Repeating the same tasks estimates variation conditional on those tasks rather than representativeness of future work. Power calculations also rely on specified distributional and variance assumptions.

## Key numbers

- Ten runs; score ranges2.2–6.0 pp; temperature-zero example60.6–66.6% with 1.6ppSD (Table 1).

## Methods and limits

- Fixed task set and append-only contexts.
- Repeated execution does not fix task-selection or construct uncertainty.
- Power requirements depend on assumed effect, variance and distribution.

## Source check

- Sampled quotes hold; preserve fixed-benchmark and identical-configuration scope.
- Bib503 means pending despite primary text access; do not infer missing identifier metadata from memory.
- Conditional power calculations are not universal run budgets.
- First submission date verified from the primary arXiv abstract/history page; bibliography helper remains pending after HTTP429/503.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims.
