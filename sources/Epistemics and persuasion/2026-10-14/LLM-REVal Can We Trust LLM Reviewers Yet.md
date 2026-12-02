---
type: "source"
kind: "paper"
title: "LLM-REVal: Can We Trust LLM Reviewers Yet?"
author: ["Li, Rui","Gu, Jia-Chen","Kung, Po-Nien","Xia, Heming","liu, Junfeng","Kong, Xiangwen","Sui, Zhifang","Peng, Nanyun"]
issued: "2025-10-14"
publisher: "arXiv"
link: "https://arxiv.org/html/2510.12367v1"
arxiv: "2510.12367"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["AI-assisted peer review and scientific judgment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# LLM-REVal: Can We Trust LLM Reviewers Yet?

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: LLM-REValv1§3.1,§6andAppendixA.5.2;noexecutedexperiments,manuscripts/codeunread.

## Provenance
LLM-REVal v1 preprint, read for research simulation, selected human comparisons and revision accounting.

## Who is behind it
Academic/StepFun collaborators simulate scientific writing and review. The study examines its own synthetic workflow; no real conference decisions or executed scientific results are demonstrated.

## Facts
- Research agents "predict results" rather than run experiments (§3.1; October 2025 v1; original simulation method). ^f1
- Appendix A.5.2 reports "133 overlapping issues", another 117 original-only issues, and exclusion of 56, but then uses 174 as the remaining denominator; the stated arithmetic yields 194 (original reporting discrepancy). ^f2

## Views
- The authors infer that model reviewers can reward synthetic presentation and that human/model preferences may differ. Keyword correlations do not isolate the source of bias. ^v1

## Summary
LLM-REVal studies simulated research and review loops in which agents generate manuscripts and receive model-based evaluations. The main boundary is that research results are predicted instead of obtained through executed experiments. A high simulated acceptance rate therefore measures how the manuscript and reviewer interact under this setup, rather than the success of an autonomous scientist at producing valid discoveries. Human comparisons are informative but selectively sampled: the inspected section chooses pairs with large model-score disparities, which makes the disagreement test different from a representative estimate of reviewer error. The revision analysis also limits its scope to problems potentially fixable through textual edits. It cannot establish that new experiments were successfully conducted or substantive scientific concerns resolved. Moreover, the reported issue counts do not reproduce the denominator used for the improvement percentage; the discrepancy should remain explicit rather than silently corrected to a preferred rate. A more decisive evaluation would examine executed work, independently verify results, sample manuscripts without selecting on score gaps and retain a transparent issue-level accounting trail. The current evidence supports investigation of evaluation bias and text-based revision behavior, while leaving actual conference rejection risks and scientific productivity effects unresolved.

## Key numbers
- 133 + 117 − 56 = 194, versus printed denominator 174 (Appendix A.5.2; f2).

## Methods and limits
Offline simulated review, predicted results, selected human comparison pairs and unresolved denominator; code/manuscripts unexamined.
