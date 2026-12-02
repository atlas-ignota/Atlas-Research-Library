---
type: source
kind: "paper"
title: "What LLM Forecasters Know but Don't Say: Probing Internal Representations for Calibration and Faithfulness"
author: ["Sarfati, Raphaël","Tiwari, Pratyush Ranjan","Boppana, Siddharth","Earls, Christopher J.","Varadaraj, Srikar","Ho, Eric"]
issued: 2026-07-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.08046"
arxiv: "2607.08046"
license: "CC BY 4.0"
accessed: 2026-10-13
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["AI systems as forecasters", "Evaluation statistics and benchmark reviews"]
found-by: "codex-1 (imported from dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# What LLM Forecasters Know but Don't Say: Probing Internal Representations for Calibration and Faithfulness

**Provenance.** Imported from dot. A parallel Codex reader checked [v1 HTML](https://arxiv.org/html/2607.08046v1), [PDF](https://arxiv.org/pdf/2607.08046v1), two quotations and selected appendices; I reviewed the extraction and draft. PDF checking recovered model names omitted by HTML macros. Bibliography verified with bib; repaired literal escaped Unicode from the draft.

**Who is behind it.** Goodfire/Eternis researchers evaluate activation-probing methods and models. Silico conducted experiments with human feedback and author review (PDF p. 18). Separate funding was not verified. Developer affiliations and unreplicated results limit independence.

## Facts

- On 3,020 OpenForesight rollouts, EF-8B probe and verbal estimates are "statistically indistinguishable as rankers" (v1 §4.2.2): AUROC 0.756 versus 0.758, while ECE is 0.044 versus 0.093. As of the July 2026 preprint; original experiment separating discrimination from calibration. ^f1
- Among high-impact article-ablation pairs, 107/460 have "no change in the reasoning at all" (§4.5.1). As of the experiment; original reported text-change measure based on noise-adjusted word overlap/character similarity, not direct observation of cognition. ^f2

## Views

- Sarfati and coauthors propose probes as tools for confidence calibration and investigating faithfulness, including a lie-detection interpretation (§4.5.3). Perturbation-sensitive activations motivate the method, but no inference about intentional deception follows from those measurements alone; the paper supplies no such identified mental-state test. ^v1

## Summary

The paper compares probabilities obtained from internal model activations with verbal confidence in forecasting tasks. A trained probe can make confidence estimates better calibrated without improving the ordering of correct and incorrect answers. That distinction matters: a lower calibration error does not necessarily mean the system can better identify which individual forecasts will succeed.

The authors also remove cited articles and examine how confidence, predictions and explanations change. Some perturbations with substantial prediction effects leave the explanation text nearly unchanged. This suggests a useful audit question about whether explanations reflect relevant inputs. However, the reported reasoning-change metric is a measure of text similarity. It cannot establish that underlying reasoning was unchanged or that a model intentionally concealed information.

The method depends on internal access, labeled outcomes and modeling choices. LLM judges score answers and citations, and some compact forecasting contexts are nonpublic. Appendix C's EF architecture discussion references test-grid performance, raising selection concerns; the GLM selection procedure is described differently.

Results vary by model and task. One mathematics calibration comparison favors recalibrated verbal confidence, and a leakage-controlled discrimination interval includes zero for GLM-Flash. The paper offers a promising audit technique rather than a universal replacement for verbal confidence or a validated detector of deception.

## Key numbers

- 3,020 OpenForesight rollouts; EF-8B ECE 0.044 probe versus 0.093 verbal, AUROC 0.756 versus 0.758: §4.2.2; Fact 1.
- 107/460 high-impact ablation pairs with no detected explanation-text change: §4.5.1; Fact 2.
- PDF identifies Eternis-Forecaster 8B, GLM-4.7-Flash and GLM-4.5-Air.

## Methods and limits

Activation probes, held-out comparisons and evidence-ablation experiments; internal model access and nonpublic contexts constrain reproducibility. LLM judging, architecture selection and noise adjustment affect interpretation. Appendix D's leakage-controlled AUROC interval includes zero for GLM-Flash but not GLM-Air. Text faithfulness and intentional deception are different constructs.
