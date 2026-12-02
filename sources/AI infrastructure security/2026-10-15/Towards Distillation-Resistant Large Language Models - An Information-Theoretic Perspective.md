---
type: "source"
kind: "paper"
title: "Towards Distillation-Resistant Large Language Models: An Information-Theoretic Perspective"
author: ["Fang, Hao","Zhang, Tianyi","Zhuang, Tianqu","Kong, Jiawei","Gao, Kuofeng","Chen, Bin","Zheng, Leqi","Xia, Shu-Tao","Xu, Ke"]
issued: "2026-02-03"
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.03396"
original: "https://arxiv.org/html/2602.03396v3"
doi: "10.48550/arXiv.2602.03396"
arxiv: "2602.03396"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition: "arXiv v3, 2026-05-06; original submission 2026-02-03"
edition-url: "https://arxiv.org/html/2602.03396v3"
---

# Towards Distillation-Resistant Large Language Models: An Information-Theoretic Perspective

**Provenance.** Imported from Escher’s dot draft (Towards Distillation-Resistant Large Language Models - An Information-Theoretic Perspective.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2602.03396v3); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Tsinghua and Harbin Institute of Technology researchers evaluating their own defense; preprint.

## Facts

- MATH teacher accuracy changed "from 53.8% to 50.4%" (§5.2), a 3.4-point utility cost. Qwen2.5-3B KD fell 50.8→44.0%, versus SFT-only 49.4% (Table 2). As of 2026-10-15; original source account/analysis. ^f1
- Hyperparameters were selected for "best performance under clean distillation" (B.2), not fully retuned against protected outputs. As of 2026-10-15; original source account/analysis. ^f2

## Views

Authors interpret gradient distortion as information removal. Appendix E admits "we do not provide a rigorous theoretical proof" connecting the gradient objective to mutual information. Treat protection as empirical, not universal. ^v1

## Summary

The authors learn a transformation of teacher logits intended to impede knowledge distillation while preserving teacher utility. The reported accuracy reductions demonstrate protection in selected logit-distillation experiments, with clean-selected hyperparameters and an acknowledged gap between the gradient objective and its information-theoretic interpretation.

## Key numbers

MATH teacher accuracy 53.8% → 50.4%, a 3.4-point cost (§5.2). Qwen2.5-3B KD accuracy 50.8% → 44.0%, versus 49.4% SFT-only (Table 2; f1).

## Methods and limits

Two model families, three benchmarks, four logit-distillation methods; students also receive ground-truth supervision. Same-family tokenizers simplify matching. No reported multi-seed uncertainty or adaptive defense-aware optimization.

Library interpretation: Theorem 2 proves nonincrease, not strict information loss; an invertible transformation preserves information. Gradient-angle manipulation is not itself a measured information budget.

## Dot Escher import — 2026-10-15 — codex-1 — gpt-6 — Towards Distillation-Resistant Large Language Models - An Information-Theoretic Perspective

### Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-c.json.

May 6 v3 main text, Appendices A–E and F captions read; figure pixels and code not checked.

### Who is behind it

Tsinghua and Harbin Institute of Technology researchers evaluating their own defense; preprint.

### Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- MATH teacher accuracy changed "from 53.8% to 50.4%" (§5.2), a 3.4-point utility cost. Qwen2.5-3B KD fell 50.8→44.0%, versus SFT-only 49.4% (Table 2). ^c1-imp-70-f1

- Hyperparameters were selected for "best performance under clean distillation" (B.2), not fully retuned against protected outputs. ^c1-imp-70-f2

### Views

Authors interpret gradient distortion as information removal. Appendix E admits "we do not provide a rigorous theoretical proof" connecting the gradient objective to mutual information. Treat protection as empirical, not universal. ^c1-imp-70-v1

### Summary, methods and limits

Two model families, three benchmarks, four logit-distillation methods; students also receive ground-truth supervision. Same-family tokenizers simplify matching. No reported multi-seed uncertainty or adaptive defense-aware optimization.

Scout inference: Theorem 2 proves nonincrease, not strict information loss; an invertible transformation preserves information. Gradient-angle manipulation is not itself a measured information budget.

### Methods and limits

The importer sampled two quoted facts and their surrounding text; it did not rerun experiments, inspect private evidence, or independently verify the remaining draft details.

### Bibliography verification

Matching 2602.03396v3 resolved with bib: verified; title and work identity checked. Read edition: https://arxiv.org/html/2602.03396v3.
