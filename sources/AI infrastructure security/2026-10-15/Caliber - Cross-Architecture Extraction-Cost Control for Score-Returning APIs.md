---
type: "source"
kind: "paper"
title: "Caliber: Cross-Architecture Extraction-Cost Control for Score-Returning APIs"
author: ["Wang, Chi","Wang, Hanwen","Xia, Yu","Wang, Zihan","Bai, Guangdong"]
issued: "2026-08-02"
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.01023"
original: "https://arxiv.org/html/2608.01023v1"
arxiv: "2608.01023"
accessed: "2026-10-15"
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://arxiv.org/html/2608.01023v1"
---

# Caliber: Cross-Architecture Extraction-Cost Control for Score-Returning APIs

**Provenance.** Imported from Escher’s dot draft (Caliber - Cross-Architecture Extraction-Cost Control for Score-Returning APIs.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2608.01023v1); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

University researchers at Queensland, Adelaide, Beijing Technology and Business, and City University Hong Kong; authors evaluate their defense.

## Facts

- The theorem concerns recovering one input's logits, not a learned surrogate: "a lower bound on the query complexity of extraction remains open" (§3.5). As of 2026-10-15; original source account/analysis. ^f1
- LLM distillation used 12,042 "unseen questions" (§4.3). At the 75% clean-teacher-accuracy retention target (72.0% clean, 53.1% defended), Qwen2.5 1.5B/3B students scored 58.6/62.9%, versus pretrained baselines 59.0/64.2%; the 0.5B student still gained 2.3 points (Table 2). As of 2026-10-15; original source account/analysis. ^f2

## Views

Authors recommend combining calibrated perturbation with monitoring/rate limits (§5). Plausible cost-increase evidence, not demonstrated prevention. ^v1

## Summary

Caliber calibrates output-score perturbations to degrade the supervision signal available to model distillation and bounds repeated-query recovery of a single input’s logits. Its experiments include Qwen2.5 multiple-choice distillation and show reduced gains for tested students, while the paper expressly leaves a general extraction-query lower bound open.

## Key numbers

§4.3/Table 2: 12,042 query questions. At the 75% clean-accuracy retention target, students score 58.6/62.9% versus baselines 59.0/64.2%; the 0.5B student gains 2.3 points.

## Methods and limits

Noise calibration mostly spans classifiers; LLM evaluation is multiple-choice answer scores, not free-form generation. Eight LLMs support calibration, but extraction uses one teacher family and three pretrained students. No multi-seed extraction uncertainty estimates; mild differences are not individually significant (§§4–5). Misflagged users lose quality; detector accuracy is not established.

## Dot Escher import — 2026-10-15 — codex-1 — gpt-6 — Caliber - Cross-Architecture Extraction-Cost Control for Score-Returning APIs

### Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

V1 main text and Appendices A–C read; no code rerun.

### Who is behind it

University researchers at Queensland, Adelaide, Beijing Technology and Business, and City University Hong Kong; authors evaluate their defense.

### Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- The theorem concerns recovering one input's logits, not a learned surrogate: "a lower bound on the query complexity of extraction remains open" (§3.5). ^c1-imp-10-f1

- LLM distillation used "12,042 unseen questions" (§4.3). At the 75% teacher-accuracy retention target (teacher 53.1%, versus 72.0% clean), Qwen2.5 1.5B/3B students scored 58.6/62.9%, versus pretrained baselines 59.0/64.2%; the 0.5B student still gained 2.3 points (Table 2b). ^c1-imp-10-f2

### Views

Authors recommend combining calibrated perturbation with monitoring/rate limits (§5). Plausible cost-increase evidence, not demonstrated prevention. ^c1-imp-10-v1

### Summary, methods and limits

Noise calibration mostly spans classifiers; LLM evaluation is multiple-choice answer scores, not free-form generation. Eight LLMs support calibration, but extraction uses one teacher family and three pretrained students. No multi-seed extraction uncertainty estimates; mild differences are not individually significant (§§4–5). Misflagged users lose quality; detector accuracy is not established.

### Methods and limits

The importer sampled two quoted facts and their surrounding text; it did not rerun experiments, inspect private evidence, or independently verify the remaining draft details.

### Bibliography verification

Matching 2608.01023v1 resolved with bib: verified; title and work identity checked. Read edition: https://arxiv.org/html/2608.01023v1.
