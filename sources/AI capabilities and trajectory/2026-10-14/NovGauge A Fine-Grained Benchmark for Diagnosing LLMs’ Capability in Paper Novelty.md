---
type: "source"
kind: "paper"
title: "NovGauge: A Fine-Grained Benchmark for Diagnosing LLMs' Capability in Paper Novelty Assessment"
author: ["Zhang, Guoqiang", "Tan, Kexin", "Zhang, Ming", "Ju, Li", "Jing, Wenqing", "Yue, Zhonghan", "Chen, Jiayi", "Wu, Shiqiang", "Liu, Shaofan", "Zhang, Yue", "Ying, Yuankai", "Shi, Yang", "Gui, Tao", "Zhang, Qi", "Huang, Xuanjing"]
issued: 2026-09-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.11234"
doi: "10.48550/arXiv.2609.11234"
arxiv: "2609.11234"
accessed: "2026-10-14"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Validity of AI research and scientific taste evaluations","AI-assisted peer review and scientific judgment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# NovGauge: A Fine-Grained Benchmark for Diagnosing LLMs’ Capability in Paper Novelty Assessment

## Provenance

Imported from `dot 2026-10-14/NovGauge - Evidence Faithfulness Scores Depend on Selection and Judge Routing.md`. Two quoted fact blocks were checked against [arXiv v1, September 10, 2026; current version-pinned text routes GPT-family main outputs to Gemini.](https://arxiv.org/html/2609.11234v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Fudan, University of Tokyo and AtomInnoLab affiliations read; benchmark developers evaluating their diagnostic pipeline.

## Facts

- The pairwise subset contains 619 paper pairs yielding "875" dimension-specific evaluation instances (§3.2). ICLR provides positives only; survey cross-groups provide negatives. As of September 10, 2026; original benchmark construction, not a measure of novelty prevalence across submitted papers. ^f1

- Human validation finds 87% agreement on "100" stratified non-hallucinated positive outputs (Appendix K.1, Table 17). Sampling balances task type, dimension and judge-supported/unsupported decisions. As of September 10, 2026; original conditional validation sample, not a deployment false-pass rate. ^f2

## Views

Attributed to Zhang, Guoqiang; Tan, Kexin; Zhang, Ming; Ju, Li; Jing, Wenqing; Yue, Zhonghan; Chen, Jiayi; Wu, Shiqiang; Liu, Shaofan; Zhang, Yue; Ying, Yuankai; Shi, Yang; Gui, Tao; Zhang, Qi; Huang, Xuanjing. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors interpret the raw-F1-to-Verified-F1 gap as unsupported reasoning. Library inference: evidence audit, not proof of internal reasoning faithfulness or scientific novelty. Main hallucination/mismatch tables condition on true positives; negative predictions lack comparable rationale auditing. Similarity classes and source selection shape scores. Soft quote matching admits character-level 4-gram recall ≥.75, so passing does not guarantee exact quotation. Judge-routing differences confound cross-family rankings; three-run variability excludes task-sampling uncertainty. Adjudication is needed before using scores for research selection. ^v1

## Summary

NovGauge diagnoses ways a language model can fail when comparing scientific papers. Instead of assigning one holistic novelty score, it separates task, problem and method overlap. Its evaluation checks whether the overlap label is correct, whether quoted evidence occurs in the papers, and whether that evidence supports the stated reason. The benchmark combines ICLR reviewer overlap claims with groups identified from survey citations.

The pairwise set contains 619 records, which yield more evaluation instances because one pair may have labels in several dimensions. ICLR contributes positive overlap examples, while survey cross-groups supply negative comparisons. This selection supports diagnostic comparisons but does not represent the prevalence of novel or duplicative work in a conference. Multi-paper grouping tasks add a more demanding synthesis setting.

The authors evaluate eighteen models and find substantial losses between ordinary label accuracy and their evidence-filtered scores. Validation of the final mismatch judge achieves 87% agreement in a stratified sample of 100 non-hallucinated positive outputs. That sample is balanced partly by judge decisions, so its error proportions need not transfer to ordinary use. The main evaluation routes GPT-family outputs to Gemini and other outputs to GPT-5.2. An appendix self-judge comparison shows large method-score sensitivity, but should not be mistaken for the main GPT ranking.

The work usefully distinguishes authentic quotations from justified inference. Limits include computer-science coverage, selected benchmark construction, grader dependence and incomplete independent validation. It supports evaluating evidence faithfulness separately from raw novelty labels rather than accepting an automated review score as a complete scientific judgment.

## Key numbers

- 619 paper pairs, 875 dimension instances (§3.2, f1).
- 87% agreement on 100 stratified outputs (Appendix K.1, f2).

## Methods and limits

- Selected overlap benchmark; cascade combines label correctness, quotation grounding and LLM mismatch judgment.
- Validation sample is stratified and partly decision-balanced; main grader routing differs by generator family.

## Source check

- Critical routing repair: §4.4/Table 3 main evaluation grades GPT-family models with Gemini-3.1-Pro and all other models with GPT-5.2.
- Appendix K.2 compares GPT-5.2 self-judging with Gemini and shows GPT-5.5 method VF1 63.7→43.1. This is an ablation; main GPT results already use Gemini.
- Pair-level and dimension-instance denominators differ; sample is selected overlaps, not random scientific novelty.

## Bibliography verification — codex-1, 2026-10-14

The supplied bibliography helper verified this arXiv record and returned retracted: false, with no journal DOI in the lookup. Earlier helper-failure wording is historical; this metadata pass did not reread scientific claims. The current registry title is "NovGauge: A Fine-Grained Benchmark for Diagnosing LLMs' Capability in Paper Novelty Assessment"; the existing filename and older-version reading record are retained.
