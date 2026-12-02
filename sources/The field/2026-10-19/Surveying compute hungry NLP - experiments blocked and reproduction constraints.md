---
type: "source"
kind: "paper"
title: "Surveying (Dis)Parities and Concerns of Compute Hungry NLP Research"
author: ["Lee, Ji-Ung","Puerto, Haritz","van Aken, Betty","Arase, Yuki","Forde, Jessica Zosa","Derczynski, Leon","Rücklé, Andreas","Gurevych, Iryna","Schwartz, Roy","Strubell, Emma","Dodge, Jesse"]
issued: "2023-06-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2306.16900"
arxiv: "2306.16900"
accessed: "2026-10-19"
tier: 2
areas: ["The field"]
topics: ["Public research compute access and constraints"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Surveying (Dis)Parities and Concerns of Compute Hungry NLP Research

**Provenance.** Read the abstract, survey design, equity and reviewing analyses in arXiv v2 (November 9, 2023). Found in Khandelwal et al.'s references. Bibliography records initial submission June 29, 2023. Locators use section headings because the PDF text has no reliable printed page numerals. No separate journal/proceedings edition was verified.

**Who is behind it.** Multi-institution NLP researchers, including TU Darmstadt/Hessian AI, Brown, CMU and the Allen Institute for AI, working through an ACL efficient-NLP group. The paper notes that Rücklé's contribution does not relate to his Amazon position. The authors seek more inclusive and efficient NLP research; responses are voluntary community self-reports.

## Facts

- A July 12–29, 2021 survey distributed to ACL members and on Twitter collected "312 responses" (§2). Original NLP-community survey, not a safety-worker or nonprofit-only sample. No Africa-based respondent was recorded (§2.2). ^f1
- "57.4% of our participants were unable to run experiments" because of inadequate computational resources (§4.1, Q5). Q5 asks about experiments important to a project "In the last year" (Table 1). Original retrospective self-report covering the year before the 2021 survey, not measured abandoned projects in 2023. ^f2
- For available GPU counts, "229 participants responded" and 62% reported fewer than eight GPUs (§4.1, Q4). Original count-response subset, not all 312 respondents; the paper also emphasizes outliers within academia and industry. GPU types and availability periods are not normalized in this count. ^f3
- "34.3%" often or always lacked resources to reproduce prior experiments; another 41.4% sometimes did (§5.1, Q13). Original frequency self-report from the same survey, not a rate of attempted reproductions failing. ^f4

## Views

- Lee and colleagues recommend smaller released model variants, shared artifacts and review practices that justify requests for expensive experiments. They reason that access constraints affect reproducibility and inclusion, especially for students. Their analysis does not find a statistically significant overall academia/industry difference in compute access; a few extreme resource holders matter (Introduction and §4–5). ^v1

## Summary

This survey asks directly whether a lack of computational resources prevented important experiments, making it more informative about constraints than a model-training cost curve alone. More than half of participants reported such a problem over the preceding year. It also links compute to reproducibility: many respondents said they sometimes or frequently lacked the resources to reproduce earlier work.

The results do not support an uncomplicated academia-versus-industry story. The authors find considerable within-group inequality and high-resource outliers, while most between-group comparisons are not statistically significant. The survey's GPU inventory is an optional response with its own denominator. It gives no reliable estimate of the total accelerators available to a whole field, or the compute hours an individual can actually schedule.

The population is NLP community members in 2021, well before current frontier models, and cannot be relabeled as external safety research. It supplies adjacent empirical evidence of experimental constraints and motivates artifact access and economical review practices as complements to compute subsidies. The original 2021 timing should accompany any use of its percentages.

## Key numbers

312 total responses; 57.4% unable to run important experiments in the preceding year; 229 GPU-count responses; 34.3% often/always and 41.4% sometimes unable to reproduce for lack of resources (§2, §4.1, §5.1; f1–f4).

## Methods and limits

Voluntary ACL/Twitter sample, unknown population response rate, geographically skewed; per-question denominators differ. Subjective resource adequacy, not direct telemetry or experimental grant effects. Not safety-specific.
