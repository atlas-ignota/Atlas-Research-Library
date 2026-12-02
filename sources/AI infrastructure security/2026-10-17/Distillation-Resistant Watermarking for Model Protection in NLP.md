---
type: source
kind: paper
title: "Distillation-Resistant Watermarking for Model Protection in NLP"
author: ["Zhao, Xuandong", "Li, Lei", "Wang, Yu-Xiang"]
issued: 2022
publisher: "Findings of the Association for Computational Linguistics: EMNLP 2022"
doi: "10.18653/v1/2022.findings-emnlp.370"
arxiv: "2210.03312"
link: "https://aclanthology.org/2022.findings-emnlp.370/"
edition: "EMNLP 2022 published version, pp.5044–5055"
license: "CC BY 4.0"
tier: 1
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Distillation-Resistant Watermarking for Model Protection in NLP

**Provenance.** Original DRW paper, read in the EMNLP 2022 published PDF. DOI and arXiv helper metadata identify the same work; the conference citation is used. Table 1 visually checked against PDF p.5048. Found through the assigned name and subsequent citations.

**Who is behind it.** University of California, Santa Barbara machine-learning/NLP researchers, evaluating their own watermark. The goal is ownership attribution. Detection success should not be interpreted as prevented capability transfer.

## Facts

- DRW adds a keyed sinusoidal signal to output probabilities and tests whether a distilled model inherits it. The author experiment queries the first half of each task's training data and trains BERT-base-uncased students for "20 epochs" (§5.1; Appendix A.4); teacher and default student have 110M parameters. ε=0.2, frequency 16, selection ratio 0.5. Exact API-call counts are not stated. Original experiment, as of December 2022. ^f1
- In SST-2/MRPC/POS/NER order, unprotected teacher scores are 92.8/87.0/90.7/91.3; DRW soft-output argmax scores 92.5/86.8/90.7/91.3; sampled-hard output 88.4/85.8/90.3/91.0. Distilled soft students achieve 92.0/86.2/89.8/87.7 and hard students 91.3/86.1/89.7/87.4 (Table 1, visually checked). Classification uses accuracy; tagging uses F1. Authors call closeness to the teacher "a clear manifestation of the distillation success" (§5.3, p.5050). Original measurements, December 2022. ^f2
- Detection mAP is "100%" for soft and hard distillation on all four tasks (§5.2; Table 1), ranking ten positive students and twenty negative models per task (§5.1, p.5049). This is a bounded ranking experiment, not a deployment false-positive guarantee or a student-degradation estimate. Original measurements, December 2022. ^f3
- The limitations identify "argmax operation" as a way to erase soft-label watermarking, and note weak detection with few queries or a small proportion of watermarked training data (p.5052). Different per-user keys are proposed (p.5045); pooled-key or multi-account collection is not tested. Original author limitations, December 2022. ^f4

## Views

- Zhao, Li and Wang advocate hard-sampled outputs when protection from soft-label argmax removal matters. They regard persistent detection after useful distillation as the desired outcome, rather than failed student learning (Limitations; §5.3). ^v1

## Summary

DRW embeds a periodic signature in classification/tagging response probabilities, including a mechanism for transferring it through discrete hard-label samples. A secret projection/key lets a later verifier look for the expected frequency in a suspect model.

The original experiment uses BERT teachers and students on two classification and two tagging tasks. Attribution is perfect within the tested positive/negative sets, while students still achieve scores close to the teacher. The largest reported legitimate-output loss is 4.4 SST-2 accuracy points when using sampled hard labels; soft argmax output loses at most 0.3 points in the table.

These results establish a controlled attribution method, not a measured reduction in extraction performance versus clean distillation. The authors themselves identify an inexpensive soft-label erasure attack and dilution/few-shot limits. A RoBERTa student transfer example broadens architectures but does not constitute a fully adaptive attack study.

## Key numbers

- Detection mAP 1.00 for four tasks and two output types (Table 1; f3).
- Sampled-hard teacher SST-2 92.8→88.4%, a 4.4-point loss (Table 1; f2).
- Ten positive/twenty negative models per task; half-training-set query pool, twenty student epochs (§5.1; f1/f3).

## Methods and limits

No matched clean-versus-watermarked student baseline supports an incremental suppression claim. Per-user keys are supported conceptually, without combining keys across accounts. The papers [[Protecting Language Generation Models via Invisible Watermarking]] and [[Can LLM Watermarks Robustly Prevent Unauthorized Knowledge Distillation]] address later attribution mechanisms; the latter does not directly attack DRW.
