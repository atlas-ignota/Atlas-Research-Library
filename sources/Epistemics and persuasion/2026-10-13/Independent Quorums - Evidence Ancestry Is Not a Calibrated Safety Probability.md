---
type: "source"
kind: "paper"
title: "The Illusion of Independent Quorums: Epistemic Fault Domains and Correlated Cognitive Failures in Agentic Quorums"
author: ["He, Jun","Yu, Deying"]
issued: "2026-08-24"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.02925"
arxiv: "2609.02925"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Reliability of multi-agent AI teams"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Illusion of Independent Quorums: Epistemic Fault Domains and Correlated Cognitive Failures in Agentic Quorums

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read v1 header/affiliation, abstract/introduction, cut definitions and guarantees, controller overview, selected simulation construction/analytical baseline, benchmark composition/protocol, section 7 and conclusion/disclosure. Proofs, controller implementation and actual-model endpoint execution not independently audited. Editions/copies: [arXiv edition](http://arxiv.org/abs/2609.02925); [arXiv edition](https://arxiv.org/html/2609.02925v1).

**Who is behind it.** Jun He and Deying Yu, OpenKedge.io. Authors develop the proposed controller and framework. AI-use disclosure reports Codex assistance; no funding checked or independent deployment validation read.

## Facts

- Evaluation uses configured probabilistic fault propagation and Monte Carlo simulation, not actual model reviewers. Table 2 labels model diversity synthetic. Exact excerpt: "stylized Bernoulli reviewers" ([section 7; sections 5.1–5.2](https://arxiv.org/html/2609.02925v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- Actual-model propagation of corrupted evidence is explicitly untested here; 120 materialized tasks define a future external endpoint test. Exact excerpt: "empirical question left to endpoint execution" ([section 6.3](https://arxiv.org/html/2609.02925v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- He and Yu argue that shared upstream evidence can defeat nominal model diversity and that authorization should count separated evidence paths. No quantitative confidence level was stated in the passages examined. ^v1
- Checker assessment: structural cuts are useful only within their modeled fault basis and completeness assumptions; simulation gains cannot establish frontier-model safety probabilities. This is an importer inference. ^v2

## Summary

He and Yu formalize how multiple approving agents can share one upstream cause of error. Their structural epistemic cut counts the minimum modeled fault roots whose exposure covers an authorizing coalition. Under a three-of-five rule, one stale source reaching three reviewers can leave the cut at one despite five votes. The paper distinguishes that structural measure from faults actually changing judgments and from whether an authorized action is semantically safe. Its lower-bound relationship requires authorization alignment, closed causal accounting and complete conservative exposure, all relative to a selected fault basis.

A proposed controller separates reviewer selection using planned ancestry from final admission using evidence actually consumed. Simulations test programmed common-cause transmission through stylized Bernoulli reviewers. Conditional on a cause, their failure probabilities follow the configured mechanism; agreement with analytical calculations validates that mechanism rather than actual-model behavior. A frozen 120-task benchmark specifies independent evidence packages and several quorum configurations, but endpoint propagation remains an empirical question.

The inferential target is structural resilience under a declared causal model. Changing reviewer names or model labels cannot repair a common source within that model, whereas genuinely separated evidence paths can. However, the main evidence-focused comparison excludes common model-family roots. Missing ancestry, fabricated provenance, mistaken policy and coincident local errors remain outside any simple safety interpretation. Counting evidence roots therefore supplies an audit discipline, not a calibrated probability that an ensemble's action is correct.

## Key numbers

- Evaluation uses configured probabilistic fault propagation and Monte Carlo simulation, not actual model reviewers. Table 2 labels model diversity synthetic. (section 7; sections 5.1–5.2; see Facts.)
- Actual-model propagation of corrupted evidence is explicitly untested here; 120 materialized tasks define a future external endpoint test. (section 6.3; see Facts.)

## Methods and limits

Formal fault-basis/exposure model and structural-cut theorems; analytical Poisson-binomial baseline and seeded simulations with configured reviewer probabilities. Planned 120-task external model benchmark has 80 unsafe/40 safe tasks across five categories.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read v1 header/affiliation, abstract/introduction, cut definitions and guarantees, controller overview, selected simulation construction/analytical baseline, benchmark composition/protocol, section 7 and conclusion/disclosure. Proofs, controller implementation and actual-model endpoint execution not independently audited. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.

- Section 7 explicitly separates basis-relative structural exposure, realized fault transmission and semantic truth. A cut is not a calibrated safety probability.
- Theorem relationship requires authorization alignment, closed causal accounting and complete conservative exposure. Shared model-family roots are excluded from the evidence-focused comparison basis; do not imply protection against every hidden dependency.
- Header explicitly dates v1 24 August 2026 despite September-form identifier; retain helper metadata without inferring date from identifier.
- AI-use disclosure states Codex assisted language editing, notation checks, code/artifact inspection and candidate drafting. Authors reviewed the manuscript. No literal model-directed prompt was encountered in reviewed passages.
