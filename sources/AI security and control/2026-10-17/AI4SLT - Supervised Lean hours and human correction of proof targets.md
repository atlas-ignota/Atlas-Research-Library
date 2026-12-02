---
type: "source"
kind: "paper"
title: "AI4SLT: Empirical Processes in Lean 4 for Formal Statistical Learning Theory"
author: ["Zhang, Yuanhe","Lee, Jason D.","Liu, Fanghui"]
issued: "2026-02-02"
publisher: "arXiv"
arxiv: "2602.02285"
link: "http://arxiv.org/abs/2602.02285"
tier: 1
license: "CC BY 4.0"
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AI4SLT: Empirical Processes in Lean 4 for Formal Statistical Learning Theory

## Provenance
Found through searches for supervised hours in large Lean projects. Read arXiv v2 PDF §§1, 5 and acknowledgments, checking the primary [PMLR record](https://proceedings.mlr.press/v306/zhang26cd.html) and [project link](https://github.com/YuanheZ/lean-stat-learning-theory). Bib verified. The PMLR/ICML 2026 edition and arXiv versions are the same work; v2 is dated June 10, 2026. Earlier review records used the title Statistical Learning Theory in Lean 4: Empirical Processes from Scratch.

## Who is behind it
Warwick, UC Berkeley and Shanghai Jiao Tong mathematical/statistical-learning researchers report their own formalization. Acknowledged support includes Warwick, NSF, ONR, Open Philanthropy and Warwick–SJTU funding. They advocate human–AI collaboration; the effort account and intervention categories are self-assessed, with no independent time audit.

## Facts
- Using Claude Code with Opus 4.5, the project reports "∼500 hours of supervised development" (§1 contribution 4, p. 2), about 30,000 Lean lines and compilation without sorry or axiom. Original self-report as of v2 June 2026; this is an absolute project-effort estimate, with no AI-free comparator or stated clock/accounting protocol. ^f1
- The workflow account draws on "∼60 preserved task specifications" (§5, p. 8). Humans supply target statements, Mathlib infrastructure and proof plans; agents construct tactics. Original June 2026 description; preserved task documents are evidence of workflow, not prospective time logs. ^f2
- Authors report unstructured instructions "fail roughly 70% of the time" and structured tasks reduce first-attempt failure to roughly 15% (§5.1, p. 9). Original June 2026 before/after self-report; no trial counts, allocation procedure or uncertainty are supplied, so these are not matched-condition estimates. ^f3
- They say they "caught three such cases" of misformalized goals that survived multiple AI self-checks (§5.3, p. 9): an unjustified gap bound, an impossible disjunction and an invalid rectangle bound. The next sentence says the agent "persistently reported sorry" in each. Original June 2026 account; the juxtaposition with the preceding description of successful type-checking is ambiguous. This note does not classify them as three incorrect accepted kernel proofs. ^f4

## Views
- Zhang and colleagues say the bottleneck was often explicit articulation of the mathematics, rather than tactic construction (§5.4). They recommend human review of target statements, counterexamples for substantial inequalities, and reassessing the goal when a sorry persists (§5.3). These recommendations follow their own project experience. ^v1
- They characterize the project as evidence that structured collaboration can accelerate formalization (§1). Without an AI-free effort baseline, the source does not quantify acceleration. ^v2

## Summary
AI4SLT is unusually useful as an absolute effort account for a substantial human–AI mathematical formalization. It builds probability and empirical-process infrastructure in Lean using Mathlib, including Gaussian concentration, Dudley's entropy integral and regression applications. The paper attributes roughly 500 supervised hours to the project using Claude Code/Opus 4.5. It does not identify individual contributors' time, explain whether simultaneous supervision or unattended agent execution counts, or split planning, proof, review and integration.

The workflow depends on structured task documents. Humans identify exact Lean targets and existing APIs, spell out proof plans and revise specifications when agents get stuck. The Gaussian logarithmic-Sobolev density extension illustrates four successive task versions: adding dependencies alone was insufficient, while decomposition and a domain/shift argument finally made the proof tractable. Declaration-level categories retrospectively describe how much human guidance was needed; they are not shares of human hours.

The authors caught mathematically wrong targets by constructing counterexamples. Their wording leaves uncertain whether any such goal was actually accepted by Lean: they first warn of successful proofs of misformalized statements, then say each illustrated attempt retained sorry. That uncertainty matters when recording escaped-error counts. The final claimed absence of sorry/axiom is author-reported and was not independently rerun. This work is a research library built using Mathlib, not evidence that all 30,000 lines were reviewed and merged upstream into Mathlib or maintained through a representative update.

## Key numbers
- §§1, 5: approximately 500 supervised development hours, 30,000 Lean lines and 60 preserved task specifications (f1–f2).
- §5.1 p. 9: roughly 70% unstructured-instruction failure versus 15% structured first-attempt failure, without denominators (f3).
- Table 1 classifies declarations by human-intervention level. Its percentages are not used here as effort shares; this run did not verify the table geometry against a rendered page.

## Methods and limits
Single-project observational self-report; retrospective declaration/specification tracing; no randomized or matched AI-free baseline, time-accounting protocol, review-cost split, independent reproduction or measured maintenance outcome. Technical source scope is mathematical formalization rather than software requirement elicitation.
