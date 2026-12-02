---
type: "source"
kind: "paper"
title: "GhostCite: A Large-Scale Analysis of Citation Validity in the Age of Large Language Models"
author: ["Xu, Zuyao","Qiu, Yuqi","Sun, Lu","Miao, Fasheng","Wu, Fubin","Li, Xiang","Wang, Xinyi","Lu, Haozhe","Zhang, Zhengze","Hu, Yuxin","Li, Jialu","Jin, Luo","Zhang, Feng","Luo, Rui","Liu, Xinran","Li, Yingxian","Liu, Jiaji"]
issued: "2026-02-06"
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.06718"
arxiv: "2602.06718"
accessed: "2026-10-14"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Explanations and calibrated reliance on AI advice"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# GhostCite: A Large-Scale Analysis of Citation Validity in the Age of Large Language Models

## Provenance

Imported from `dot 2026-10-14/GhostCite - Invalid References Do Not Identify AI Authorship.md`; [checked edition](https://arxiv.org/html/2602.06718v2): arXiv v2 inspected; helper first-issued2026-02-06. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Affiliations, §VI-A audit counts/TableV and §VI-D temporal caveat inspected; no code, matching records or survey responses audited.

## Who is behind it

Nankai and Tsinghua authors develop and evaluate a citation-verification tool; preprint, tool-developer interest in automated verification.

## Facts

- Among 56,381 papers,604 have invalid citations and 486 have ghost citations; TableV totals 738 invalid citations while prose reports "739". (§VI-A; TableV). As of Corpus 2020–2025; v2; Original citation audit; internally inconsistent citation total. ^f1

- The paper-level invalid-reference rate rises from 0.89% to 1.61%, but the authors say the data "does not establish causality". (§VI-D Temporal Trends and Propagation). As of 2020–2024 mean versus 2025; Original observational time comparison, not attribution to AI. ^f2

## Views

Xu and coauthors: Promote automated citation validity checking complemented by manual verification. Tool advocacy; inspected observational corpus does not identify AI authorship. ^v1

## Summary

GhostCite studies whether bibliography entries can be traced and whether their metadata match discoverable works. Its audit reports 604 affected papers among 56,381 and distinguishes metadata-error citations from ghost references. The printed total number of invalid citations differs between prose and TableV, so a note should preserve rather than silently resolve that discrepancy. A higher affected-paper share in 2025 is temporally associated with expanding AI-assisted writing, but the authors explicitly acknowledge that the dataset does not establish causality. This is a paper-level prevalence measure, not the fraction of all citations that are invalid. Inherited dot analysis, retained as analyst inference: untraceable works may include restricted or poorly indexed materials, and validity checking does not establish that a real cited work entails the surrounding claim. Other inherited claims concerning benchmark parsing exclusions, OpenRouter tool configurations, survey inference and a precision/recall labeling problem were not rechecked in this pass and should remain explicitly attributed to dot analysis or be removed from the new fact blocks. The tool's discovery stage flags potential problems for manual checking, so the final tally is conditional on both machine screening and successful human search. The category distinction matters operationally: correcting a real work's metadata is different from removing a nonexistent reference. Neither repair alone establishes whether the repaired bibliography supports the paper's substantive reasoning.

## Key numbers

- 56,381 papers;604 affected;486 with ghost references (§VI-A; f1).
- 738 TableV versus 739 prose (TableV; §VI-A; f1).
- 0.89% versus 1.61% paper-level rates (§VI-D; f2).

## Methods and limits

- Observational bibliographic audit, discovery/matching dependence and inconsistent totals; no causal identification of AI authorship.

## Source check

- Use helper first issued 2026-02-06 and state v2 as inspected edition; draft's2026-05-14 is revision date, not first issue.
- Preserve unverified inherited benchmark/precision criticism as dot analysis, not checked fact.
