---
type: source
kind: report
title: "Estimating training compute of deep learning models"
author: ["Sevilla, Jaime", "Heim, Lennart", "Hobbhahn, Marius", "Besiroglu, Tamay", "Ho, Anson", "Villalobos, Pablo"]
publisher: "Epoch AI"
link: "https://epoch.ai/publications/estimating-training-compute"
accessed: 2026-10-19
tier: 1
areas: ["AI infrastructure security"]
topics: ["Training compute declarations and estimation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
issued: 2022-01-20
license: "Creative Commons Attribution"
status: unreviewed
standing: noncanonical
---

# Estimating training compute of deep learning models

**Provenance.** Read the original January 20, 2022 Epoch methodology article and appendices through its current public HTML, found by following the JRC report's method citation. The site now uses /publications/; earlier /blog/estimating-training-compute versions are the same work.

**Who is behind it.** Epoch researchers specializing in AI scaling and compute governance. Their retrospective methods were designed to estimate already-published systems from available reporting; this is not a study with privileged access to provider logs. The article acknowledges comments and technical advice but states no project-specific funding.

## Facts

- Its object is "the number of floating point operations (FLOP) used to train the system"; methods use architecture/data or hardware/time (Introduction). As issued 2022; original methodology building on OpenAI's 2018 AI and Compute, https://openai.com/index/ai-and-compute/ (original not separately read this run). ^f1
- A convention can double a quantity: "one multadd is two FLOP" (Introduction, Multadds / FMAs). As issued 2022; original accounting explanation, relevant before comparing reported units. ^f2
- The suggested hardware prior is "a utilization rate of 0.3 for large language models" and 0.4 for other networks (Method 2, Step 3). As issued 2022; recommendation rather than a run measurement. Its Image GPT worked example yields 8.1e21 FLOP using 2,500 V100-days, 125e12 FLOP/s and 30% utilization (Example: Image GPT). ^f3
- Appendix B says two-method estimates "differ by no more than a factor of 1.7" for models where both could be computed. Footnote 6 rounds this to "within a factor of 2". As issued 2022/current page; original comparison of methods, not a declared-FLOP accuracy audit. ^f4
- The authors recommend "counting the pre-training compute as part of the total training compute" but "do not recommend counting the tweak runs" (Appendix C). As issued 2022; original accounting recommendation. ^f5

## Views

- Epoch recommends operation counting where possible because utilization is difficult to estimate, and comparing both methods as a sanity check (Conclusion). Confidence is qualitative. ^v1
- The authors caution that profilers can overcount, undercount or omit operations, especially beyond the forward pass (Method 2, About GPU utilization rates; Appendix A). This is their experience with tools tested in 2022; it does not establish the capabilities of all later profilers. ^v2

## Summary

This foundational methods article explains how publicly reported model details can be translated into FLOP. Operation counting combines forward-pass work, an approximate backward/forward ratio and the number of training examples and epochs. Hardware estimation combines chip time, number representation, peak throughput and utilization. The second approach introduces assumptions even when a developer publishes chip-hours, because those hours do not state how much useful arithmetic was performed.

The Appendix B comparison supports consistency of the two approaches on a selected historical sample. It is frequently cited in later compute-governance discussions, including the JRC report. Its evidential boundary matters: both estimates can depend on disclosed ingredients, and consistency does not establish that a developer reported its run truthfully or included every compute stage. The linked comparison sheet is a further data artifact; the comparison agent read its export and found nine historical rows, whereas the JRC's later Figure 4 refers to 23 models. This note does not reconcile those editions.

The article also clarifies accounting conventions, including two FLOP per multiply-add and inclusion of final-model pretraining while excluding architecture-search runs. Its utilization defaults and profiler comments are dated 2022. Current notification comparisons should use contemporary hardware and match the Commission's cumulative-compute definition rather than treating these defaults as timeless measurements.

## Key numbers

- Appendix B maximum discrepancy 1.7x; footnote 6 approximate description 2x (f4).
- Recommended utilization priors 0.3 for LLMs, 0.4 otherwise (f3).

## Methods and limits

Retrospective estimation and worked examples; selected comparison sample, no confidential logs or regulator findings. Technical formulas and layer tables were read but not independently recomputed throughout. The archival page retains later author biographies; those should not be treated as 2022 affiliations.
