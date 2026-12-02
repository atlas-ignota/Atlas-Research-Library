---
type: "source"
kind: "paper"
title: "Betting for Sim-to-Real Performance Evaluation"
author: ["Chen, Yujia","Mahboob, Zaid","Weng, Bowen"]
issued: "2026-07-13"
publisher: "Robotics: Science and Systems XXII"
link: "https://doi.org/10.15607/rss.2026.xxii.090"
doi: "10.15607/rss.2026.xxii.090"
arxiv: "2604.24018"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Betting for Sim-to-Real Performance Evaluation

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read published main paper; supplementary proofs/code not audited. Author order differs from arXiv. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

RSS 2026 paper, Iowa State/NIST-supported. Method proponents; limited hardware evidence alongside synthetic and simulated tests.

## Facts

- Hardware reference positioning-error mean is estimated from 119 trials; comparison uses overlapping 30-sample windows. "119 trials" (Section III-B, PDF page 9). As of 2026-07; original. [Source checked](https://www.roboticsproceedings.org/rss22/p090.pdf). ^f1
- Locomotion target is a fixed simulated environment rather than deployed physical humanoid hardware. "fixed MuJoCo environment" (Section III-C, PDF page 9). As of 2026-07; original. [Source checked](https://www.roboticsproceedings.org/rss22/p090.pdf). ^f2

## Views

- Chen and colleagues argue synthetic distribution banks can improve scalar-mean estimates without physically reproducing the tested robot. Plausible demonstrated example; not a universal replacement for matched simulators. ^v1

- Dot reader assessment: ideal-Kelly comparisons use target moments, so distinguish oracle gains from executable approximations. The paper acknowledges absent guarantees for the practical method's approximation quality and assumes independent identically distributed samples. Its no-edge test does not directly establish lower estimation error. Overlapping hardware windows are not independent replications, and the reference mean is estimated from the same dataset. ^v2

## Summary

Chen, Mahboob and Weng propose estimating robot performance through sequential betting against a bank of simulator-derived distributions. The conceptual contribution is to use information about a scalar payoff distribution rather than require a simulator that reproduces the robot's full mechanics. Their practical method reweights the distribution bank as observations arrive. The paper combines synthetic examples, computational simulations and a physical pick-and-place study, making its relevance to limited-trial evaluation more concrete than a purely theoretical proposal.

The hardware reference mean comes from 119 trials. Comparisons then reuse overlapping windows of 30 observations, so the displayed replications do not constitute independent hardware datasets and the reference value itself retains sampling uncertainty. The locomotion study treats a specified MuJoCo environment as the target reality; it does not test a deployed humanoid. Ideal Kelly comparisons rely on target moments, while executable approximations have weaker guarantees. Wealth growth diagnoses a betting edge under assumptions and should not be read as a probability that the estimator beats Monte Carlo.

This is evidence that carefully structured surrogate information can improve some performance estimates with few physical observations. It does not replace interval validation or establish acceptable deployment risk. Any evaluation proposal should separately state its sampling assumptions, access to target information and uncertainty in the reference outcome before translating estimation gains into safety assurance.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Hardware reference positioning-error mean is estimated from 119 trials; comparison uses overlapping 30-sample windows. (Section III-B, PDF page 9; see Facts).

## Methods and limits

Sequential betting estimates scalar means; hardware reference is uncertain and overlapping windows are not independent replications. Authors argue synthetic distribution banks can improve scalar-mean estimates without physically reproducing the tested robot. Plausible demonstrated example; not a universal replacement for matched simulators.

Analyst: ideal-Kelly comparisons use target moments, so distinguish oracle gains from executable approximations. The paper acknowledges absent guarantees for the practical method's approximation quality and assumes independent identically distributed samples. Its no-edge test does not directly establish lower estimation error. Overlapping hardware windows are not independent replications, and the reference mean is estimated from the same dataset.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2604.24018); checked passages are linked individually in Facts.
- [Draft edition or publisher page](https://www.roboticsproceedings.org/rss22/p090.pdf).
- The imported draft records 2026-07; bibliographic-helper issuance is 2026-07-13. The checked edition is identified by its source links; these labels need not describe the same publication event.
- RSS Sydney, July 13-17, 2026.

## Related works

- [[Betting for Sim-to-Real Performance Certificates]] is a distinct work: different arXiv identifiers, author sets and methods. Certificates studies conditional anytime coverage; Evaluation studies estimator efficiency and simulation-assisted evaluation. Each has its own source record.
