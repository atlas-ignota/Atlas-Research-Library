---
type: "source"
kind: "paper"
title: "Counting Moves, Weighing Voices: Bayesian Dialectical Argumentation for Calibrated Multi-LLM Councils under Persistent Adversaries"
author: ["Stan, Ionel Eduard","Napoletano, Paolo"]
issued: "2026-10-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.02005"
arxiv: "2610.02005"
accessed: "2026-10-15"
license: "CC BY4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Reliability of multi-agent AI teams"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Counting Moves, Weighing Voices: Bayesian Dialectical Argumentation for Calibrated Multi-LLM Councils under Persistent Adversaries

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** 1–D.6 and F.5–F.11; remaining appendices, figures/code uninspected. Milano–Bicocca preprint, publicly funded; authors evaluate their method, no independent replication reported.

## Facts

- Reliability fitting uses labeled calibration data; baselines receive same label budget. Source text: "per-agent BDA is a supervised aggregator" (§3, reliability model). source edition 2026-10-01; original documented statement; checked 2026-10-15. ^c2i-20261015-026-f1
- Clean binary BDA per-agent accuracy.751 vs majority.734; same-label isotonic recalibration removes calibration advantage, not attack accuracy claims. Source text: "erases BDA’s calibration edge" (§7; clean numerical results Table2/§6). source edition 2026-10-01; original documented statement; checked 2026-10-15. ^c2i-20261015-026-f2

## Views

Authors advocate reliability-weighted aggregation, including negative weights for consistently incorrect agents. Conditional evidence, not a guarantee against adaptive manipulation or support for more debate. ^c2i-20261015-026-v1

## Summary

Three-agent councils, fixed answer sets and labeled history constrain transfer. Attacked accuracy declines with extra debate in eleven of twelve tested cells (F.5); initial-response weighting drives robustness. Hostility must become visible in calibration; confusion-matrix benefits additionally require stable error structure. Online refitting remains untested (§9).

The multi-option confusion score is a tempered composite likelihood; calibration depends on validation, not Bayes alone. Zero marginal aggregation calls excludes generating the council and labels. Library note: trustworthy aggregation needs independent truth anchors and tests of behavior changes after evaluation.

## Key numbers

- Clean binary BDA per-agent accuracy.751 vs majority.734; same-label isotonic recalibration removes calibration advantage, not attack accuracy claims. (§7; clean numerical results Table2/§6).

## Methods and limits

Dot reading record: Read main text/tables, D.1–D.6 and F.5–F.11; remaining appendices, figures/code uninspected. Milano–Bicocca preprint, publicly funded; authors evaluate their method, no independent replication reported.

Checked the two cited passages and relevant context, not every retained draft claim.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read main text/tables, D.1–D.6 and F.5–F.11; remaining appendices, figures/code uninspected. Milano–Bicocca preprint, publicly funded; authors evaluate their method, no independent replication reported.

Edition note: arXiv2610.02005v1,1 Oct2026.

## Versions and access

- https://arxiv.org/abs/2610.02005
- https://arxiv.org/html/2610.02005v1
