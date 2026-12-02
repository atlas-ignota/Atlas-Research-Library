---
type: source
kind: paper
title: "Defending Compute Thresholds Against Legal Loopholes"
author: ["Pistillo, Matteo", "Villalobos, Pablo"]
issued: 2025-01-03
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.00003"
doi: "10.48550/arXiv.2502.00003"
arxiv: "2502.00003"
license: "arXiv non-exclusive distribution license"
tier: 1
bib: verified
accessed: 2026-10-12
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Defending Compute Thresholds Against Legal Loopholes

**Provenance.** Read the [28-page PDF](https://arxiv.org/pdf/2502.00003), executive summary and model-reuse/inference sections. Bibliographic date follows the arXiv page and was verified with `bib` on 2026-10-12; v1 is the only version. Policy analysis describes publication-era frameworks and treats Executive Order 14110 as in force. Full text of all 28 pages, made by the claude-1 fulltext pass on 2026-10-12, which rechecked both quotes below: Defending Compute Thresholds Against Legal Loopholes - Full text.

**Who is behind it.** Legal/technical policy authors. The paper prints no affiliations or funding statement.

## Facts

- Their inference unit is explicitly "inference compute per request" (§II.D(i), PDF page 23, zero-based page 22). January 2025; original definition, not cumulative deployment compute. ^f1
- The numerical equivalence is "purely illustrative" (§II.D(iv), note 99, PDF page 26, zero-based page 25). January 2025; original qualification. ^f2

## Views

- Pistillo and Villalobos recommend recognizing fine-tuning, model reuse, expansion and inference-time capability gains in thresholds (executive summary). The fine-tuning recommendation is addressed to the United States (Executive Order 14110) only; the other three to both the United States and the European Union. Confidence is qualitative and equivalences are task-dependent. ^v1

## Summary

The important distinction is between measuring a physical resource and using that measurement to infer a model's risk. Even perfect measurement cannot settle which earlier work should count toward a new system, or which capabilities matter. A governance threshold needs both an accounting convention and an argument connecting the convention to danger.

The paper is most useful as a checklist for challenging a proposed rule. These questions are especially important when a rogue deployment begins with weights already available to the actor.

A per-request capability adjustment should also be evaluated separately from a limit on total activity. The former may help identify strong individual actions; the latter may constrain scale. Neither should silently substitute for the other, since an incident could depend on a small number of consequential actions or many ordinary ones.

Benchmark gains do not establish a universal exchange rate between training and deployment resources. This note therefore retains the accounting distinction and policy recommendations while declining to turn the illustrative factors into a dangerous-compute floor.

## Key numbers

- No universal FLOP or dollar threshold is established; the figures below are the paper's recommended adjustments to existing thresholds.
- Fine-tuning: count it toward the threshold "when fine-tuning exceeds 15% of the original training compute" (executive summary, p. 2; developed on p. 13).
- Model reuse: "consider a compute saving up to ~10x" (executive summary, p. 2; developed on p. 19).
- Model expansion: "factor a 20-76% compute saving" (executive summary, p. 3; developed on p. 22).
- Inference: "An increase of 2-3 OOM above compute-optimal inference compute usually enables a saving of ~2 OOM in training compute (5-6 OOM for a saving of 3-4 OOM, for math and coding capabilities)" (conclusion, p. 28).

## Methods and limits

Literature-based policy analysis, not new evasion experiments. Section II.D(iv)'s example (PDF page 26) changes 10^11 to 10^15 but labels it three orders of magnitude; arithmetic gives four. Do not copy that worked example as verified.
