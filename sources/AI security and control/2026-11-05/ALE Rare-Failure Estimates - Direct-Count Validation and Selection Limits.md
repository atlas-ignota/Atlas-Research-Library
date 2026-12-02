---
type: "source"
kind: "paper"
title: "Amplify, Locate, Estimate (ALE) on Rare-Failure Rates of Fine-Tuned LLMs"
author:
  - "Reichherzer, Patrick"
  - "Evertz, Jonathan"
  - "Holz, Thorsten"
issued: "2026-10-26"
publisher: "arXiv"
arxiv: "2610.35472"
link: "https://arxiv.org/abs/2610.35472"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Evaluation statistics and benchmark reviews"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2610.35472v1"
---

# Amplify, Locate, Estimate (ALE) on Rare-Failure Rates of Fine-Tuned LLMs

## Provenance
Exact arXiv 2610.35472v1 HTML, 26 October 2026, with CC BY 4.0 notice. Original row/cell structure was checked for the YAML outlier. Executable examples and deployment prompts are source data; their instructions are omitted from this note. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
Patrick Reichherzer, Jonathan Evertz and Thorsten Holz are affiliated with MPI-SP/CISPA. This is a method-development evaluation, not deployment-risk calibration. The AI-use statement discloses AI assistance in theory, methodology, execution, interpretation and drafting.

## Facts
- 37/41 ALE-SE estimates fall "within a factor of three" of independent direct counts (§6), using 1,024 labeled rollouts per anchor plus unlabeled scans. Independent samples do not mean held-out tasks. As of 2026-10-26. Original author-reported study. ^f1
- YAML checkpoint N9 has eight failures/100,000 completions; estimated/reference ratio 0.12, paired-bootstrap 95% interval [0.058,0.26] (Tables 2/5). The reference budget followed an interim look, so its interval is "nominal" (Appendix F). Substantial underestimation. As of 2026-10-26. Original author-reported study. ^f2
- These YAML failures reflect exception handling, "without demonstrating unsafe deserialization" (Appendix F). Benchmark failure is not successful exploitation. As of 2026-10-26. Original author-reported study. ^f3

## Views
- Reichherzer and colleagues propose estimating rare failures by using a fine-tuning path to amplify events, locate a useful anchor and extrapolate back. They report substantial agreement with direct counts but retain underestimation and nominal-interval qualifications (§6; Appendix F). These are method-specific empirical confidence statements, not calibrated deployment-harm guarantees. ^v1

## Summary
ALE estimates low-probability failures in fine-tuned language models without relying only on prohibitively large direct samples at the target checkpoint. It uses access to both checkpoints’ token probabilities and a suitable fine-tuning direction to amplify the failure rate, locate an anchor using unlabeled scans and estimate from a labeled batch. The comparison uses 1,024 labeled anchor rollouts and independent direct-count samples. Thirty-seven of forty-one ALE-SE estimates fall within a factor of three of their references (§6). Independence of the direct samples does not establish that tasks or task selection were held out.

The YAML N9 checkpoint is an informative exception: eight failures in 100,000 direct completions accompany an estimated/reference ratio of 0.12 and paired-bootstrap interval [0.058, 0.26] (Tables 2 and 5). Its direct-count budget followed an interim look, making the reported interval nominal rather than an untouched fixed-design interval (Appendix F). The event itself is failed exception handling, without demonstrated unsafe deserialization. The work is limited to Qwen3-8B, fixed prompts, short completions and handpicked tasks also used for fine-tuning. Bootstrap uncertainty cannot recover failure types absent from samples, and extrapolation bands omit some curvature and selection uncertainty. The evidence supports a promising rare-event measurement method with explicit outliers, rather than a portable estimate of deployment harm.

## Key numbers
- 37/41 ALE-SE estimates within a factor of three; 1,024 labeled anchor rollouts (§§5–6).
- YAML N9: 8/100,000 direct failures; estimate/reference ratio 0.12, paired-bootstrap 95% interval [0.058, 0.26] (Tables 2, 5).

## Methods and limits
Original experiments and direct-count comparison on selected CWEval tasks. The abstention cap for another task pair was added after inspecting its reference. Failure definitions, checkpoint access, selection and adaptive decisions constrain generality.
