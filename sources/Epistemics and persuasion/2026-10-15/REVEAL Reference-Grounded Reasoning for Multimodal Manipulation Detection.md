---
type: "source"
kind: "paper"
title: "REVEAL: Reference-Grounded Reasoning for Multimodal Manipulation Detection"
author: ["Zhou, Jun","Hu, Bingwen","Wang, Yaxiong","Zheng, Zhedong","Wang, Yongzhen","Zhang, Yuchen","Liu, Ping"]
issued: "2026-05-27"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.28459"
arxiv: "2605.28459"
accessed: "2026-10-15"
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Safeguards against AI persuasion"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# REVEAL: Reference-Grounded Reasoning for Multimodal Manipulation Detection

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Method-developer preprint; benchmark authenticity labels, not verified news truth.

## Facts

- Inference gallery contains 170K authentic image–text pairs from VisualNews , covering over 40,000 public figures. Source text: "170K authentic image–text pairs" (§4). source edition 2026-05-27; original documented statement; checked 2026-10-15. ^c2i-20261015-065-f1
- DGM4 binary accuracy is 93.18; cross-dataset MDSM average is 71.71 , different evaluation settings. Source text: "93.18" (Tables1/4). source edition 2026-05-27; original documented statement; checked 2026-10-15. ^c2i-20261015-065-f2

## Views

Authors argue external evidence complements artifact detection and permits adaptation without retraining. Ablations support benefits under available references; the claim of inherently resolving generalization is stronger than the tests establish. ^c2i-20261015-065-v1

## Summary

Training-partition separation does not alone document inference-gallery overlap, near-duplicate originals or coverage under novel events. Retrieval accuracy, provenance, missing references and poisoned evidence need separate evaluation. Authenticity of an image-caption pair is not truth of associated claims.

Table1 text-grounding F1 is 75.34 versus ASAP's 76.52; gains are not universal across metrics. Top2 sensitivity underscores dependence on retrieval quality. Reference-library updates still require acquisition and processing, despite no parameter updates. No prospective deployment or adaptive poisoning evaluation is reported. Library note: compare matched evidence access and report coverage-conditioned performance, false positives and abstention before recommending operational verification use.

## Key numbers

- Inference gallery contains 170K authentic image–text pairs from VisualNews , covering over 40,000 public figures. (§4).
- DGM4 binary accuracy is 93.18; cross-dataset MDSM average is 71.71 , different evaluation settings. (Tables1/4).

## Methods and limits

Dot reading record: Read prose/equations/tables; figures, referenced appendix and code uninspected. Method-developer preprint; benchmark authenticity labels, not verified news truth.

Importer check of two quoted Facts blocks and source identity. Retained assessment/methods prose outside checked facts remains draft material unless separately mentioned in this audit.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Rendered byline is malformed near final authors; root bib should confirm complete author list. HTML explicitly labels CC BY-NC-ND4.0.

The dot draft reported this broader reading scope: Read prose/equations/tables; figures, referenced appendix and code uninspected. Method-developer preprint; benchmark authenticity labels, not verified news truth.

## Versions and access

- https://arxiv.org/html/2605.28459v1
