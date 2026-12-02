---
type: "source"
kind: "paper"
title: "Do AI assistants help students write formal specifications? A study with ChatGPT and the B-Method"
author: ["Capozucca, Alfredo","Yampolskyi, Daniil","Goldberg, Alexander","Cristiá, Maximiliano"]
issued: "2025-01-20"
publisher: "arXiv"
arxiv: "2502.07789"
link: "http://arxiv.org/abs/2502.07789"
license: "CC BY 4.0"
tier: 1
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Human effort in AI-assisted formal verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Do AI assistants help students write formal specifications? A study with ChatGPT and the B-Method

## Provenance
Found while searching for human review and correctness of AI-written specifications. Read the helper's arXiv v1 PDF, especially §§III–VI. Bibliography verified. The later CSEE&T 2025 conference appearance is another version of this work; the replication package is [Zenodo13914857](https://doi.org/10.5281/zenodo.13914857), not a second study. No package analysis was rerun here.

## Who is behind it
University of Luxembourg and Rosario/CIFASIS formal-methods researchers; funded by Luxembourg's AI4Education project. Course instructors recruit and grade their students. This is an exploratory educational evaluation of ChatGPT, rather than an industrial proof-engineering trial.

## Facts
- The design is a "single group pretest-posttest quasi-experiment" (§III-A, p. 2). Recruitment yielded six students in 2023 and ten in 2024 after seven weeks of B-Method instruction (§III-B, p. 3). Original May 2023/May 2024 cohorts, reported January 2025. No concurrent control or randomized condition order. ^f1
- Students had up to "120 minutes" for each requirements-to-B activity (§III-D, pp. 4–5). First they used AtelierB 4.7.1 and course materials; the subsequent similarly scoped task added optional ChatGPT access. Original 2023/24 procedure; actual elapsed completion times are not reported. ^f2
- Each instructor "individually provided" a correctness percentage before consensus (§III-C, p. 4). Grading covers state, initialization, abstraction, operations, invariants and syntax/types; proof of invariant discharge is "not part of the assessment". Original 2023/24 assessment, not a proof-success measure. ^f3
- Across both cohorts, "no increase in performance" was observed in any dimension in median correctness (§IV-A, p. 6). Original 2023/24 observation; authors also note some individual improvements and do not have a controlled causal estimate of AI harm. ^f4
- Without a control group, it is "difficult to conclude" whether pre/post effects arise from AI (§VI, p. 10). Original authors' explicit limitation: small samples, fixed order and different activities. ^f5

## Views
- Capozucca and colleagues conclude that ChatGPT did not improve overall B-specification correctness in these cohorts, though it could help identify state variables or operations (§IV-A). They associate lower trust/reuse with better artifacts, using questionnaire reports and normalized edit distance; this association does not show distrust itself causes better specifications. ^v1

## Summary
The work studies the act of formalizing informal requirements, rather than filling a supplied theorem's proof. Students in the final year of a computing degree write B abstract machines. The first task is an ordinary graded course activity; after recruitment and feedback, participants attempt a second task with access to ChatGPT and submit the interaction logs. The conditions use the same room, tools, materials and duration, and instructors judge the tasks comparably complex. The treatment is always second, so task differences, feedback, learning and cohort/model changes remain possible explanations for any difference.

Two instructors independently apply a weighted rubric and reconcile discrepancies. Operation specification carries the largest weight; invariant discovery is assessed without requiring discharge of invariant-preservation proofs. This makes the result specifically about specification correctness under an educational rubric. It cannot be interpreted as a measured failure rate among mechanically accepted proofs.

The authors find no overall improvement and report a correlation between limited reuse of model answers and better submissions. They also inspect prompting behavior among a selected subset of sufficiently correct, high-reuse submissions. That subgroup analysis generates hypotheses about interaction strategies rather than identifying a causal recipe. The paper states that the free ChatGPT versions differed between the two years; exact per-participant model versions and settings are not controlled. It does not time review, correction or completion, and provides no integration or maintained-update outcome.

## Key numbers
- §III-B p. 3: six and ten participants in separate cohorts; seven-week B instruction (f1).
- §III-D p. 4:120-minute activity caps (f2), not observed average time.
- This note does not transcribe Table II's mean percentages because its flattened extraction interleaves rows; the prose supports the median finding recorded in f4.

## Methods and limits
Before-and-after educational study, distinct tasks, fixed condition order and self-selected small cohorts. Earlier-model B results should not be pooled with later Dafny or Lean studies as one treatment effect. No proof-discharge, professional review sensitivity, reviewer time or accepted-production-defect measurement.
