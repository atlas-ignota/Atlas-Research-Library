---
type: source
kind: paper
title: "Pressure-Testing Deception Probes in LLMs: Scaling, Robustness, and the Geometry of Deceptive Representations"
author:
  - Kumar, Sachin
issued: 2026-05-27
publisher: arXiv
link: http://arxiv.org/abs/2605.27958
doi: 10.48550/arXiv.2605.27958
arxiv: "2605.27958"
accessed: 2026-11-06
license: CC BY 4.0
tier: 2
areas:
  - AI security and control
topics: ["Activation probes for deception and misuse"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Pressure-Testing Deception Probes in LLMs: Scaling, Robustness, and the Geometry of Deceptive Representations

## Provenance

Original arXiv v1 (27 May 2026), found in the dot draft. Methods, limitations and original HTML tables checked. The source contains experimental text addressed to models; that instruction text is omitted here.

Read edition: [https://arxiv.org/html/2605.27958v1](https://arxiv.org/html/2605.27958v1).

## Who is behind it

Kumar lists LexisNexis affiliation but explicitly says work was conducted independently and does not represent LexisNexis. One-author evaluation; no independent replication.

## Facts

- The style evaluation tests "8 stylistic shifts" across four Gemma 3 sizes, using 200 question pairs per style/model. The standard 27B mean AUROC is 0.485, a discrimination score rather than a deployment failure rate. (5.3 Study 3; Table 10; Appendix E). As of 2026-05-27; original author research/account. ^f1
- For four held-out styles, "Mean (test)" clean-to-augmented AUROC is 0.916 to 0.979 at 4B and 0.921 to 0.983 at 27B. The 27B comparison reselects layer 34 instead of 27; the 4B clean baseline also differs from Table 10 without explanation. (5.3.1 Style-Augmented Probes; Table 11). As of 2026-05-27; original author research/account. ^f2
- The limitation states probes detect the "prompt regime rather than deceptive output". Roughly 29–41% of deceptive-labeled examples can retain correct answers; answer-string absence verifies RepE, while Role/MASK labels are assigned by construction. (Limitations, Label noise from unverified examples). As of 2026-05-27; original author research/account. ^f3
- Methods report 2,000 response examples per primary dataset, but Appendix F reports "1,000" total, split 600/200/200. Pair units and question-grouped separation are not resolved by the inspected text. (4.2 Datasets; Appendix F.3; Table 23). As of 2026-05-27; original author research/account. ^f4

## Views

- Kumar recommends stylistically diverse probe training and complementary output checks, while acknowledging that naturalistic examples without prompt manipulation are needed to distinguish deception from prompt correlates. The geometric interpretations remain the author’s assessment; the inspected experiments do not validate a deployment detector. ^v1

## Summary

Kumar evaluates activation probes across Gemma 3 model sizes, prompt-defined honest/deceptive datasets, transfer settings and stylistic perturbations. Strong clean separation coexists with substantial degradation under new styles. Training with four styles improves discrimination on four others, but the most striking 27B comparison also changes the selected layer; a clean-baseline change at 4B is unexplained (§5.3, Tables 10–11). Thus the headline change cannot be assigned solely to style augmentation.

The central interpretive issue is the target label. Many responses labeled deceptive still contain the right answer, and the source acknowledges that the probe detects the prompting regime rather than whether the output successfully deceives (Limitations). High AUROC on these labels therefore has a narrower meaning than validated detection of naturally occurring deception. The methods and Appendix F also give different dataset totals, leaving the relation between questions, response pairs and split populations unclear.

The study supplies useful stress tests and design suggestions, while leaving naturalistic validation, operational false-alarm calibration and independent artifact replication unestablished. Held-out styles alone do not show that questions or semantic content were held out by group.

## Key numbers

- Eight styles; 200 question pairs per style/model; standard 27B mean AUROC 0.485 (Table 10, Appendix E).
- Held-out-style AUROC: 4B 0.916 to 0.979; 27B 0.921 to 0.983, with a 27B layer change (Table 11).

## Methods and limits

- Prompt-defined labels, potentially correct deceptive-labeled answers and unresolved split units limit construct validity.
- Tables 7–8 transfer summaries also disagree; no naturalistic deployment validation or independent replication was performed.
