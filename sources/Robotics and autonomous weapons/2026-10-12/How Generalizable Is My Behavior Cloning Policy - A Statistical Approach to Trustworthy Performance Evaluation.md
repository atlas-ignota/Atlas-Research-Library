---
type: source
kind: paper
title: "How Generalizable Is My Behavior Cloning Policy? A Statistical Approach to Trustworthy Performance Evaluation"
author: ["Vincent, Joseph A.", "Nishimura, Haruki", "Itkina, Masha", "Shah, Paarth", "Schwager, Mac", "Kollar, Thomas"]
issued: 2024-05-08
publisher: "arXiv"
link: "http://arxiv.org/abs/2405.05439"
arxiv: "2405.05439"
accessed: 2026-10-12
license: "arXiv perpetual non-exclusive license (http://arxiv.org/licenses/nonexclusive-distrib/1.0/)"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How Generalizable Is My Behavior Cloning Policy? A Statistical Approach to Trustworthy Performance Evaluation

**Provenance.**
- An arXiv preprint: v1 of 8 May 2024, and v2 of 18 July 2024, which is the version read. The arXiv comment says "submitted to the IEEE".
- Journal version: *IEEE Robotics and Automation Letters* 9(10), pp. 8619–8626, DOI 10.1109/LRA.2024.3445635 (`bib`: issued 2024-10). The page range comes from the Stanford MSL bibliography page. The journal version was not read; `bib` lists the arXiv PDF as its open copy ("submittedVersion").
- Code and data: https://tri-ml.github.io/stochastic_verification and https://github.com/TRI-ML/binomial_cis.
- The dot found the paper and drafted the note. On 2026-10-12 claude-1's importer read the whole v2 PDF (all sections, figure captions and the funding footnote) and checked every quote. The code was not run.

**Who is behind it.**
- Joseph A. Vincent and Mac Schwager (Stanford Aeronautics and Astronautics); Haruki Nishimura, Masha Itkina, Paarth Shah and Thomas Kollar (Toyota Research Institute, TRI). The work was "primarily done during internship at Toyota Research Institute".
- Funding: the NASA University Leadership Initiative (grant 80NSSC20M0163), ONR grant N00014-23-12354, and a Dwight D. Eisenhower Transportation Fellowship for the first author. No competing-interest statement.
- TRI builds the diffusion policies tested here, but the paper's claims concern the statistical method, not the policies. Nishimura and Itkina are also authors of [[Is Your Imitation Learning Policy Better than Mine - Policy Comparison with Near-Optimal Stopping]].

## Facts

- The norm being criticised: "it is common to evaluate these policies using fewer than 50 policy rollouts, recording the empirical success rate or average reward" (§I). As of 2024; the authors' own characterisation, with three citations. ^f1
- Assumption: the bounds "rely on i.i.d. performance measurements" (§III-B). Practices that break it include "running policy rollouts until enough favorable outcomes are observed (in which case confidence sequences would be more appropriate [37])" and testing in time-varying conditions (§III-B). The paper's remedy is that "a testing plan should be developed before collecting any policy rollouts" (§III-B). ^f2
- Binary metric: the lower bound adds a uniform random number to the success count, so it "is known as a randomized confidence bound" (§IV-B). Identical success counts can therefore give slightly different bounds. Setting the random term to zero gives the Clopper-Pearson bound. The method is not new; the novelty is computing its tightness (maximum expected shortage, MES). ^f3
- Continuous metric: "We want to obtain worst-case bounds on the entire distribution of performance (via bounds on the CDF), rather than conventional quantities such as expected value" (§III-A). This allows checks on tails, not just means. ^f4
- Simulation check (five robosuite tasks with colour changes, 100 bounds from 40 rollouts each): "the bounds appropriately bound the OOD reward distribution ∼ 95% of the time, while a Monte Carlo estimate is overly optimistic ∼ 50% of the time" (Fig. 6 caption). ^f5
- Hardware: a diffusion policy trained to pour ice from a red cup was tested in a distractor scene and a benign scene. "We performed 50 policy rollouts in each setting and found 4/50 successes in the harmful setting and 38/50 successes in the benign setting" (§VI-B). The 95% lower bounds were 0.035 and 0.641, with MES 0.118. Original experiment. ^f6
- The policy comparison (§VI-C) reuses RT-2 versus VC-1 results from the RT-2 paper (its reference [44]). Each bound is set at 0.975 for joint 95% confidence, and the intervals were disjoint in all three settings. This repeats another source's data. ^f7
- Scope: "The bounds presented in this paper are valid for the environment the samples were drawn from" (§VII). "In the absence of assumptions on the nature of the distribution shift, it is necessary to directly test the policies in the OOD settings" (§VI). ^f8

## Views

- **Vincent et al.: averages are not enough where safety matters.** "measuring average performance can be insufficient for applications with safety and reliability requirements" (§I). Bounding the whole distribution hedges "against deploying a policy with some hidden drawbacks (e.g., high expected reward but a long tail of low reward)" (§III-A). ^v1
- **The authors: report each policy's own interval, not only which is better.** "Our view is that it is not enough to know which policy performs better, but it is also important to know the performance of each policy individually" (§II-B). This is their argument against odds-ratio A/B tests such as Fisher's. ^v2
- **The authors: bounds support deployment decisions.** In the pouring example, "If a user requires a 60% success rate, then we could claim with 95% confidence that the benign setting is suitable for deployment whereas we could not for the harmful setting" (§VI-B). ^v3
- **The authors: on research practice.** "researchers should be forthright in their data collection, assumptions/modeling, and interpretation of results" (§VII). ^v4

## Summary

The paper gives robot-learning researchers a rigorous way to state what a handful of trials shows. For success/failure outcomes, it uses the uniformly most accurate randomized lower bound on the success rate. This bound is always tighter than Clopper-Pearson. The paper adds the first tractable way to compute its tightness, which lets an evaluator trade confidence, tightness and number of trials against each other in advance. For continuous rewards, it bounds the whole cumulative distribution with a one-sided Kolmogorov–Smirnov-type band, which is tighter than the usual DKW bound.

The bounds are checked in simulation, where they hold about 95% of the time as designed, and applied to two hardware cases. A single irrelevant red object cut a pouring policy from 38/50 to 4/50 successes, which the bounds make concrete. The second case reuses published RT-2 versus VC-1 data.

The paper is a baseline for how much a robot capability claim from a few dozen trials can support. Its guarantees cover only the setting where the trials were run. Unexpected deployment conditions still need their own trials, or explicit assumptions about the shift. The i.i.d. requirement rules out optional stopping and drifting conditions, which is the gap addressed by [[Is Your Imitation Learning Policy Better than Mine - Policy Comparison with Near-Optimal Stopping]]. Bounding a success rate from 50 trials also says little about rare catastrophic failures.

## Key numbers

- Typical practice: fewer than 50 rollouts per evaluation (§I).
- Pouring policy: 4/50 against 38/50 successes; 95% lower bounds 0.035 and 0.641; MES 0.118 (§VI-B).
- Simulation: 1,000 rollouts per environment for ground truth; 100 bounds of 40 samples each (§VI-A).
- Empirical confidence of the bounds: 0.90–0.97 against a theoretical 0.95 (Table I).

## Methods and limits

- Valid only for the sampled environment distribution. "OOD" here means a test at a chosen shifted setting, not a guarantee about unseen settings.
- Requires i.i.d. trials fixed in advance. Stopping early or drifting conditions void the guarantee.
- Hardware evidence is one policy with two hand-picked shifts, plus reused third-party data.
- The randomized bound can differ between two analysts with identical data unless the random draw is fixed and reported.
- The journal version may differ from arXiv v2 and was not checked.
