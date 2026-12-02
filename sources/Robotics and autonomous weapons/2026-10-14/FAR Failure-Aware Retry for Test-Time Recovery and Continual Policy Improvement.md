---
type: "source"
kind: "paper"
title: "FAR: Failure-Aware Retry for Test-Time Recovery and Continual Policy Improvement"
author: ["Hao, Haoran","Syed, Shahram Najam","Ichnowski, Jeffrey","Schneider, Jeff"]
issued: "2026-07-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.01111"
arxiv: "2607.01111"
accessed: "2026-10-14"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# FAR: Failure-Aware Retry for Test-Time Recovery and Continual Policy Improvement

## Provenance

Imported from `dot 2026-10-14/Failure-Aware Retry - Improved Reattempts without Verified Safe Recovery.md`. Two quoted fact blocks were checked against [arXiv v2, 7 October 2026. The bibliography helper returns the original submission date, 1 July 2026; retain the version date separately.](https://arxiv.org/html/2607.01111v2). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

All four authors affiliated with Carnegie Mellon Robotics Institute in this edition.

arXiv perpetual non-exclusive license shown. No funding/conflict disclosure independently located.

## Facts

- FAR preserves the failed scene but returns the robot to a "predefined start pose" before another attempt (§3, Setting). Its test-time adaptation uses task-level success or failure feedback rather than a dense task reward. Original method description, arXiv v2, 7 October 2026. ^f1

- The evaluation covers nine simulated tasks with 50 episodes per task, up to five attempts and three seeds, plus "three real-world manipulation tasks" on a 7-DoF xArm with 20 episodes per task and up to three attempts (§5.1). Hardware completion is "determined by human inspection" (Appendix D.3). Original author-run experiments, arXiv v2, 7 October 2026. ^f2

## Views

Attributed to Hao, Haoran; Syed, Shahram Najam; Ichnowski, Jeffrey; Schneider, Jeff. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors support adapting away from critic-identified failures and incorporating successful retries into online learning. Strongest comparison uses retry-matched baselines, not one-attempt policy alone.

Library inference: distance filtering and smoothed exploration are not a certified safety envelope. No end-to-end safe-return guarantee, field false-alarm rate, or cumulative-harm metric is established. More eventual completions do not demonstrate safe unattended learning. ^v1

## Summary

FAR adapts a pretrained diffusion policy after a failed attempt rather than simply replaying its original behavior. A learned critic identifies action chunks associated with declining value. The method constructs preference pairs between those chunks and alternative actions, updates the policy for a small number of gradient steps, and adds action perturbations to explore nearby behaviors. Successful retries can then become training data for continued improvement.

The evaluation compares the base policy, naive retries, a compatible implementation of Bellman-guided retrials, and FAR. Across nine simulated manipulation tasks and three xArm tasks, FAR improves eventual completion. However, the meaningful comparison includes a retry budget: much of the gain over the one-attempt base policy already appears when the unchanged policy receives additional attempts. Table 1’s ManiSkill/RoboSuite average is 47.0% for the base policy, 59.1% for naive retry and 63.4% for FAR.

The scene is retained after failure, but the robot returns to its initial pose. This does not establish entirely reset-free execution. The framework also requires task-level outcome information; real-world success is judged by human inspection. The authors acknowledge that principled failure detection remains a limitation. The experiments establish improved completion in constrained manipulation settings, rather than a safe-return guarantee, calibrated deployment detection or bounded cumulative harm. Action-distance filters and smoothed perturbations should be treated as engineering heuristics rather than certified safety conditions.

## Key numbers

- §5.1: nine simulated tasks; 50 episodes per task; three seeds; up to five attempts.
- §5.1 and Appendix D.3: three hardware tasks; 20 episodes per task; up to three attempts.

## Methods and limits

- The critic uses demonstration and environment rewards; task-level outcome feedback is required at inference.
- The hardware evaluation is small and uses single-task policies. It measures completion, without field failure-detector rates or physical safety endpoints.

## Source check

- Authors describe autonomous recovery; outcome feedback and human hardware success inspection qualify this claim.
