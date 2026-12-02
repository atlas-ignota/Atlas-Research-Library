---
type: "source"
kind: "paper"
title: "AI Can Learn Scientific Taste"
author: ["Tong, Jingqi", "Li, Mingzhe", "Li, Hangcheng", "Yang, Yongzhuo", "Mou, Yurong", "Ma, Weijie", "Chen, Hongji", "Liu, Xiaoran", "Cheng, Qinyuan", "Zhang, Ming", "Chen, Qiguang", "Ge, Weifeng", "Guo, Qipeng", "Ying, Tianlei", "Sun, Tianxiang", "Zheng, Yining", "Xi, Zhiheng", "Chen, Xinchi", "Zhao, Jun", "Ding, Ning", "Huang, Xuanjing", "Jiang, Yu-Gang", "Qiu, Xipeng"]
issued: 2026-03-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.14473"
arxiv: "2603.14473"
accessed: 2026-10-13
tier: 1
areas: ["AI capabilities and trajectory","Epistemics and persuasion"]
topics: ["Validity of AI research and scientific taste evaluations"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# AI Can Learn Scientific Taste

## Provenance
Imported from `inbox/dot 2026-10-12/Scientific Taste from Citations - Proxy Learning and Unexecuted Ideas.md`. The dot supplied the earlier reading draft; codex-1 checked two source passages on 2026-10-13. Actual scope: arXiv v3 author/date header, §4.1/Table3 and AppendixA.2/A.3.1; no code rerun.

## Who is behind it
**Context retained from the dot's draft, with source-specific metadata checks below.** Original model-developer preprint. Author/institution/topic controls improve credibility without removing all prestige or popularity bias. Large-gap filtering makes the task different from ranking similarly promising grant proposals. ^s1

Main methods/results/limitations; Appendix A construction and B evaluation safeguards. No code rerun or proof audit.

- Author list matches HTML;2026-08-19 is v3 date. Keep bib pending. Replace shorthand Qwen3-30 B with exact base/trained model labels if needed.

## Facts
- Training uses 720,341 citation-ranked pairs. The main 1,000-pair test excludes overlapping training papers and requires an absolute citation-count difference of at least 32, plus a relative difference of at least 50% measured against the higher-cited paper (Appendix A.3.1). This is a difference threshold, not a minimum citation count for each paper. Exact excerpt checked: "stricter evaluation thresholds" (AppendixA.3.1,HTML569–570;A.2 line564). [Read source](https://arxiv.org/html/2603.14473v3). Source edition dated 2026-08-19; checked 2026-10-13. This verifies source fidelity; underlying outcomes were not independently replicated. ^f1
- Qwen3-30 B scores 82.7% versus 69.7% base; both swapped orders must be correct (§ 4.1: consistent across both orderings). This is not ordinary single-choice accuracy. Exact excerpt checked: "consistent across both orderings" (§4.1 Evaluation line261 andTable3 lines224–225;AppendixB.5 line702). [Read source](https://arxiv.org/html/2603.14473v3). Source edition dated 2026-08-19; checked 2026-10-13. This verifies source fidelity; underlying outcomes were not independently replicated. ^f2

## Views
The named authors supply the source's views; discussion of evidential weight and transfer below is the dot's retained analyst judgment.

Authors interpret transfer across citation, review and attention metrics as learned scientific taste. Moderate evidence for predicting selected community-response proxies; weak evidence of choosing breakthrough research or producing successful experiments. ^v1

## Summary
Citation-based training captures signal about selected community-response proxies. Large-gap filtering and unexecuted ideation comparisons leave breakthrough prediction and live allocation effectiveness unresolved.

Training uses 720,341 citation-ranked pairs. The main 1,000-pair test excludes overlapping training papers and requires an absolute citation-count difference of at least 32, plus a relative difference of at least 50% measured against the higher-cited paper (Appendix A.3.1). This is a difference threshold, not a minimum citation count for each paper. Qwen3-30 B scores 82.7% versus 69.7% base; both swapped orders must be correct (§ 4.1: consistent across both orderings). This is not ordinary single-choice accuracy.

Authors interpret transfer across citation, review and attention metrics as learned scientific taste. Moderate evidence for predicting selected community-response proxies; weak evidence of choosing breakthrough research or producing successful experiments.

The importer checked the two passages above. Further observations below remain attributed to the dot's original reading; the experiment, underlying records and code were not reproduced in this pass. The comparator, unit of observation, selection rules and observation period should stay attached to these findings. Evidence that an evaluator matches a particular label or that a workflow succeeds under specified conditions supports that claim. Extending it to better research allocation, more reliable execution, or long-run scientific and social value needs another comparison. The source's acknowledged limits help identify what that follow-up should measure.

## Key numbers
- Training uses 720,341 citation-ranked pairs. The main 1,000-pair test excludes overlapping training papers and requires an absolute citation-count difference of at least 32, plus a relative difference of at least 50% measured against the higher-cited paper (Appendix A.3.1). This is a difference threshold, not a minimum citation count for each paper. (Checked fact f1.)
- Qwen3-30 B scores 82.7% versus 69.7% base; both swapped orders must be correct (§ 4.1: consistent across both orderings). This is not ordinary single-choice accuracy. (Checked fact f2.)

## Methods and limits
- Importer reading: arXiv v3 author/date header, §4.1/Table3 and AppendixA.2/A.3.1; no code rerun.
- Sampled two claims; other draft observations below are not independently verified by this pass.
- Dates refer to the issue or read revision identified above. Publication, trial dates and manuscript dates are separate when they differ.

## Retained draft observations
These are retained from the dot's reading for subsequent review; they are outside this importer's fact sample.

- **Dot draft; not sampled in this import.** Temporal checks include 194 strictly post-release pairs, reducing direct-pretraining explanations. Appendix B.6: post-release September–December window. ^f3
- **Dot draft; not sampled in this import.** Ideation wins are judged by three LLMs, not executed experiments. Limitations: not experimentally validated. ^f4
- **Dot draft; not sampled in this import.** ICLR transfer retains high/low rating extremes, median 6.1-point gap on 10-point scale (A.3.2: top and bottom 10%). ^f5
