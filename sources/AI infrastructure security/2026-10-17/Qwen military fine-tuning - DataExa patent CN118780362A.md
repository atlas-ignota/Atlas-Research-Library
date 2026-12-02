---
type: "source"
kind: "report"
title: "一种军事大模型的微调训练方法、装置以及设备 / A fine-tuning training method, device and equipment for a large military model"
author: ["洪万福","张连康","钱智毅","黄在斌"]
issued: "2024-10-15"
publisher: "CNIPA patent application, reproduced by Google Patents"
link: "https://patents.google.com/patent/CN118780362A/en"
report-number: "CN118780362A"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Military and police adaptation of open-weight models"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# 一种军事大模型的微调训练方法、装置以及设备 / A fine-tuning training method, device and equipment for a large military model

**Provenance.** Read application abstract, claims and detailed-description experiment in Google Patents' Chinese text with machine translation. Filed September 12, published October 15, 2024 (bibliographic fields).

**Who is behind it.** Applicant Xiamen Yuanting Information Technology (DataExa). Patent applicant seeks protection for its method; disclosed benefit claims are not independently validated.

## Facts

- The abstract specifies "基于Qwen作为预训练模型" with modified LoRA initialization for military-knowledge QA. As of October 2024; original disclosed method; Qwen version and size absent. ^f1
- Detailed description S11 builds approximately 200,000 QA pairs: "约为20w条左右". As of application publication; original training-corpus description. ^f2
- Evaluation paragraph reports training/evaluation accuracy increases of "4%和7%" over original LoRA. As of October 2024; applicant's numerical claim, not independently reproduced; relative-versus-percentage-point meaning is unspecified. ^f3

## Views

- Applicants argue projection-based LoRA initialization reduces hallucination and preserves prior capability. The evidence does not establish operational reliability. ^v1

## Summary

The evaluation rephrases questions sampled from the training QA pool. Consequently it tests nearby formulations, rather than independent military facts or field decisions. This is concrete model-adaptation disclosure, not a procurement or deployment record.

## Key numbers

- Approximately 200,000 training pairs; reported 4%/7% gains lack absolute scores and uncertainty (f2–f3).

## Methods and limits

No exact checkpoint, released test set, deployed customer, licence analysis or Alibaba response. Publication is not proof of a granted patent or PLA adoption.
