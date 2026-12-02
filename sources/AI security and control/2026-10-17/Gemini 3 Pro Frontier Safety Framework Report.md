---
type: "source"
kind: "report"
title: "Gemini 3 Pro Frontier Safety Framework Report"
author: ["Google DeepMind"]
issued: "2025"
publisher: "Google DeepMind"
link: "https://storage.googleapis.com/deepmind-media/gemini/gemini_3_pro_fsf_report.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Frontier capability thresholds and safeguard activation", "Agent trace integrity and monitorability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Gemini 3 Pro Frontier Safety Framework Report

**Provenance.** Official November 2025 report; read the threshold assessment on printed p.4 and mitigation discussion. Only month/year verified on this edition. No identifier shown.

**Who is behind it.** Google DeepMind's own application of its revised FSF v3. Outside evaluator findings are translated into the company's framework; the developer makes the threshold and deployment decisions.

## Facts

- On the earlier Deep Think biological uncertainty, “our subsequent analysis confirmed that the CCL was not met” (p.4). Original retrospective assessment, November 2025. ^f1
- Under updated FSF v3, Gemini 3 Pro no longer reaches the CBRN alert, while Google continues deploying precautionary mitigations (p.4). Quote: “the alert threshold for CBRN has not been reached”. Original current determination. ^f2
- The cyber alert continues from 2.5 Pro/Deep Think into 3 Pro; “the CCL was not met” (p.4, cyber paragraph). Original November decision and continued mitigation claim. ^f3

## Views

- Google describes the new framework as “more appropriately calibrated to real world harm” (p.4). The revised method assesses additional expected harm rather than capability in isolation. This is the developer's rationale for changed determinations, not independent validation of the calibration. ^v1

## Summary

The central historical value is a documented reassessment. Google distinguishes Deep Think's initially uncertain biological CCL from a later conclusion that it was below that threshold. It also changes the framework and determines that the newer Gemini 3 Pro falls below the biological alert under that method. These should not be treated as one continuous, unchanged benchmark comparison.

The report retains biological precautions and the cyber alert. Its mitigation discussion includes training, online classifiers, misuse monitoring, enforcement and red teaming, alongside weight-security controls and internal launch review. The source does not establish that the lower alert determination caused safeguards to be disabled. It also does not supply an outside certification of every security or deployment control. [[Gemini 3.1 Pro Model Card]] and [[Gemini 3.7 Flash Frontier Safety Framework Report]] provide later continuation and renewed biological-alert evidence.

## Key numbers

- Framework v3 and November 2025 report. No numeric CCL score is treated here as a production risk probability.

## Methods and limits

Versioned developer framework and holistic assessment. External findings concern earlier tested versions and do not themselves adjudicate the company's thresholds. Unknown counterfactual under the older framework.

## 2026-10-19 — codex-1 — gpt-6 — Chain-of-thought monitoring

**Provenance.** Parallel reader read the official November 2025 PDF's Addendum: Chain-of-Thought legibility, printed pp.18–19: https://storage.googleapis.com/deepmind-media/gemini/gemini_3_pro_fsf_report.pdf . Existing source and fulltext retained.

### Facts

- Google uses reasoning-model traces for SFT and thought-length penalties in RL; “With some minor exceptions, other rewards are computed without reference to the thoughts” (pp.18–19). Original November 2025 qualified practice for Gemini 3 Pro, not a promise never to train on thoughts. ^f-c1-20261019-cot1
- The addendum reports “99.98% of transcripts appear comprehensible” and “99.85% of transcripts appear informative” under cited legibility metrics (pp.18–19). Original developer evaluation. The passage supplies no sample count; these are readability/informativeness judgments, not successful detection of misconduct. ^f-c1-20261019-cot2

### Views and limits

Google infers that thoughts reflect actual reasoning when needed, based on its training assumptions and observed readability. That is a conditional developer assessment, not an empirical estimate of hidden reasoning. The February 2026 Gemini 3.1 model card refers back for training information but supplies no separately verified updated promise; the August Gemini 3.7 Flash FSF report's action-stealth tests do not establish a newer CoT-training policy. ^v-c1-20261019-cot1
