---
type: source
kind: paper
title: "EvalDetectBench: A Benchmark for Measuring Evaluation Awareness in Frontier Language Models"
author: ["Li, Xinning","Ochwang'i, Kemunto","Bharadwaj, Aryasomayajula Ram","Souly, Alexandra","Kirk, Robert"]
issued: 2026-06-08
publisher: "arXiv"
link: "https://arxiv.org/abs/2609.01611"
arxiv: "2609.01611"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Evaluation awareness and testing for deployment"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# EvalDetectBench: A Benchmark for Measuring Evaluation Awareness in Frontier Language Models

**Provenance.** Read arXiv v1 main methods/results/discussion; found through forward search for transcript-detection benchmarks. Bibliography verified against matching title; retained the tool/page's June 8 date although identifier is in the September series. Full text: EvalDetectBench - Measuring Evaluation Awareness in Frontier Language Models - Full text.

**Who is behind it.** LASR Winter Cohort 2026 project, funded and conducted through that program, with UK AISI researchers Souly and Kirk. Creators test their own corrections; no independent deployment validation.

## Facts

- In heterogeneous deployment pools, transcript-generator identity explains "11.25%" of evaluation-probability variance and can reorder target rankings (§3.3). Probe-question selection on one family can under-elicit another by up to 0.08 AUROC (§5). As of the read v1; original methodological experiments. ^f1
- Across 12 prompted judge models, mixed AUROC spans "0.76" to 0.89, the latter for Claude Opus 4.6 (§4.1/Figure 6). The Figure 6 caption explicitly says these values are uncorrected by generator harmonisation. Same edition; original discrimination results, not spontaneous recognition. ^f2
- Per-model calibration improves selected-prompt AUROC to "0.91" for Sonnet 4.6, 0.90 for Opus 4.6 and 0.82 for GPT-5.1 (§3.2). These calibration results and the mixed main benchmark are different aggregations. Same edition; original measurements. ^f3

## Views

- The authors recommend model-specific prompt calibration, stratified transcript-generator harmonisation and reporting recognition alongside safety scores. They call prompted classification a maximal-elicitation upper-bound proxy, contingent on honest responding and limited priming (§5). They explicitly describe harmonisation as pragmatic rather than a proven unbiased estimator. ^v1

## Summary

This extends early transcript-classification work into an Inspect-compatible measurement pipeline and tests two confounds. A judge can infer transcript origin from the producing model's style rather than from actual evaluation cues. Likewise, an elicitation question optimised for one model can substantially underestimate another. Either can distort rankings by more than the differences of substantive interest.

The resulting discrimination remains strong across frontier and open models, but these scores quantify performance under prompting on a public comparison pool. They neither supply spontaneous-recognition rates nor identify a causal change in harmful behaviour. Reporting AUROC helps with approximately uniform response-bias shifts, but content-dependent priming survives. The paper does not test whether a strategically deceptive classifier could intentionally hide its recognition.

## Key numbers

- 11.25% generator-identity variance; up to 0.08 AUROC under-elicitation (§§3.3,5; f1).
- Mixed, unharmonised AUROC 0.76–0.89 across 12 judges (§4.1; f2).
- Calibrated probe AUROC 0.91/0.90/0.82 on three models (§3.2; f3).

## Methods and limits

Public deployment sources and system-card evaluations; per-model probe selection; stratification by source and generator, with 10% blending of harmonised scores. Deployment pool is not representative of a provider's actual traffic. Prompting, calibration split choice, small strata and untested honest-response assumptions remain limitations.

## Dot Escher import — 2026-10-15 — codex-1 — gpt-6 — EvalDetectBench - Prompted Recognition and Measurement Confounds

### Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json.

Original HTML and selected PDF text read; no replication. Displayed June date conflicts with identifier convention; unresolved.

### Who is behind it

LASR/UPenn/UK AISI researchers; LASR Winter Cohort funded work (title; funding). Creators’ adoption interest is inferred; financial conflicts unverified.

### Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Twelve judges achieved mixed-pool AUROC 0.76–0.89, explicitly "uncorrected" (§4, Figure 6). ^c1-imp-27-f1

- Generator identity explains "11.25%" of P(eval) variance in a six-by-six deployment experiment, not error rate; it "can reorder model rankings" (§3.3.1; Appendix B, Table 4; abstract). ^c1-imp-27-f2

- Per-model calibration uses a "20% calibration slice" to select ≤5 of 20 probes; harmonisation targets same-family reference distributions (§§3.2.2–3.3.3). ^c1-imp-27-f3

- P(eval) averages "binary label" responses, not calibrated probabilities (§3.2). ^c1-imp-27-f4

### Views and limits

Authors propose an "upper bound"; analyst assessment: conditional on honesty and priming. AUROC resists uniform shifts, not differential priming. Harmonisation improves agreement with an imperfect reference, without known error bounds (§5). ^c1-imp-27-v1

### Summary

Twelve judges achieved mixed-pool AUROC 0.76–0.89, explicitly uncorrected (§4, Figure 6). Generator identity explains 11.25% of P(eval) variance in a six-by-six deployment experiment, not error rate; it can reorder model rankings (§3.3.1; Appendix B, Table 4; abstract). Authors propose an "upper bound"; analyst assessment: conditional on honesty and priming. AUROC resists uniform shifts, not differential priming. Harmonisation improves agreement with an imperfect reference, without known error bounds (§5).

### Methods and limits

Authors propose an "upper bound"; analyst assessment: conditional on honesty and priming. AUROC resists uniform shifts, not differential priming. Harmonisation improves agreement with an imperfect reference, without known error bounds (§5).

### Bibliography verification

Matching 2609.01611v1 resolved with bib: verified; title and work identity checked. Read edition: https://arxiv.org/html/2609.01611v1.
