---
type: source
kind: paper
title: "Is Your Imitation Learning Policy Better than Mine? Policy Comparison with Near-Optimal Stopping"
author: ["Snyder, David", "Hancock, Asher James", "Badithela, Apurva", "Dixon, Emma", "Miller, Patrick", "Ambrus, Rares Andrei", "Majumdar, Anirudha", "Itkina, Masha", "Nishimura, Haruki"]
issued: 2025-03-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.10966"
arxiv: "2503.10966"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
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

# Is Your Imitation Learning Policy Better than Mine? Policy Comparison with Near-Optimal Stopping

**Provenance.**
- An arXiv preprint with four versions (14 March, 6 May, 17 May and 6 June 2025). v4 was read; the arXiv comment says "Accepted to RSS 2025".
- Conference version: *Robotics: Science and Systems XXI*, DOI 10.15607/RSS.2025.XXI.077 (`bib`: issued 2025-06-21). It was not compared with v4.
- Code and website: https://tri-ml.github.io/step/.
- The dot found the paper and drafted the note. On 2026-10-12 claude-1's importer read v4 from the introduction through the limitations, conclusion and acknowledgements, including Table I, and checked every quote. The supplement's proofs and hardware details (§X) were not read, and the code was not run.

**Who is behind it.**
- David Snyder (TRI and Princeton); Asher James Hancock, Apurva Badithela and Anirudha Majumdar (Princeton); Emma Dixon, Patrick Miller, Rares Andrei Ambrus, Masha Itkina and Haruki Nishimura (Toyota Research Institute).
- The work was "primarily completed during an internship at Toyota Research Institute (TRI)". Majumdar was supported by NSF CAREER award #2044149 and a Sloan Fellowship. No competing-interest statement.
- The authors propose and benchmark their own test. Hardware runs used TRI's own diffusion policies and two open-source models (Octo and OpenVLA).
- Author overlap: Nishimura and Itkina wrote [[How Generalizable Is My Behavior Cloning Policy - A Statistical Approach to Trustworthy Performance Evaluation]], which STEP builds on. Snyder, Badithela and Majumdar also wrote [[Reliable and Scalable Robot Policy Evaluation with Imperfect Simulators]].

## Facts

- The constraint: "policy comparison is fundamentally constrained by a small feasible sample size (e.g., 10 or 50) due to significant human effort and limited inference throughput of policies" (Abstract). As of 2025. ^f1
- The problem STEP addresses: re-running a batch test as data arrive inflates false positives. "Using a batch method like Barnard’s Test in sequence, conversely, violates Type-1 Error control (red)" (§V-B1, Fig. 3). ^f2
- Assumptions: STEP "essentially requires the policy evaluation results to be presented as binary success/failure metrics", and "the foundational assumption is that evaluation data are i.i.d. as all the statistical assurances are built on top of it" (§VII). The evaluator must also fix a significance level and a maximum number of trials in advance (§III). ^f3
- A tuning choice: the experiments "fix the risk budget to be uniform in order to focus on optimizing the decision regions", and "This selection is heuristically reasonable, but leaves potential for further improvements in future work" (§IV-D). ^f4
- Headline: STEP "reduces the number of evaluation trials by up to 32%" compared with sequential baselines (Abstract). In the three-task SimplerEnv comparison (Table I), STEP stopped after 392 trials, against 554 for SAVI and 578 for Lai. The infeasible oracle (SPRT) needed 289. "This stopping time is the sum by column of the stopping times for the three tasks" (Table I caption). ^f5
- Large gaps decide quickly. In FoldRedTowel, "the empirical gap in success rates was 36 percentage points (56% to 92% success)", and every sequential method decided "in 17 – 23 trials (apiece)" out of 50 (§V-C1). In CleanUpSpill (in- versus out-of-distribution scenes), "the empirical gap of 52 percentage points was detected in 7–14 trials by all methods" (§V-C1). ^f6
- Small gaps do not decide. In CarrotOnPlate with 100 trials per arm, Octo with fewer versus more distractors (68% against 59%) and Octo against OpenVLA (68% against 76%) gave no significant result for any method. "Importantly, insignificance of the test does not mean that the null hypothesis should be accepted" (§V-C2). Had the true rates equalled the observed ones, about 500 trials would have been needed: "This number is an order of magnitude larger than the current norms" (§V-C2). ^f7

## Views

- **Snyder et al.: test sequentially rather than in fixed batches.** With STEP, "the evaluator may safely append additional trials to the original samples and re-conduct statistical analysis on all the results obtained thus far without inadvertent p-hacking" (§I). The test also abstains when evidence stays weak, which reduces "the epistemic risk of overconfident (and potentially incorrect) conclusions" (§I). ^v1
- **The authors: small-gap comparisons are routinely under-powered.** They describe the 500-trial requirement as "reflecting fundamental yet often overlooked challenges in trustworthy policy comparison" (§V-C2). ^v2
- **The authors: significance is not a cure.** "if “significance at level α∗” becomes a target and not a metric, it can induce undesirable research practices"; p-values "are not a panacea" (§VII). ^v3

## Summary

STEP is a sequential hypothesis test for whether a new robot policy's success rate beats a baseline. The evaluator fixes a significance level and a maximum number of trials. Offline, the method computes stopping regions over the running success counts by solving one linear program per step, with Type-I error spread evenly over the steps. The evaluator then runs paired trials and stops as soon as the counts enter a "reject" or "accept" region. If neither is reached by the cap, the test declines to decide.

In 45 simulated success-rate pairs, STEP keeps false positives within budget. It uses the error budget more fully than the Lai and SAVI baselines, while running a batch test repeatedly breaks false-positive control. On hardware, big gaps (36 and 52 points) are confirmed within 7–23 trials. Gaps of 8–9 points stay unresolved at 100 trials, and the authors estimate roughly 500 would be needed.

The main lesson concerns how much weight robot benchmark comparisons can bear. Typical robotics evaluations of 10–60 trials can confirm only large differences, so claims that one robot model is a few points better than another usually rest on under-powered tests. STEP makes such comparisons cheaper and more honest. It still compares success rates on a fixed, i.i.d. task distribution, though, and does not measure rare catastrophic failures or deployment conditions.

## Key numbers

- Typical feasible sample: 10–50 trials (Abstract), or 10–60 (§I).
- Up to 32% fewer trials than the baselines (Abstract).
- Multitask: STEP 392, SAVI 554, Lai 578, oracle 289 trials (Table I).
- FoldRedTowel: 56% against 92%, decided in 17–23 of 50 trials. CleanUpSpill: a 52-point gap decided in 7–14 trials (§V-C1).
- CarrotOnPlate: 59% against 68% and 68% against 76% at N = 100, undecided; about 500 trials needed (§V-C2).
- Simulation: 45 alternatives, 5,000 trajectories each, Nmax = 500, α = 0.05 (§V-B).

## Methods and limits

- Binary outcomes only. Partial-credit and continuous scores are future work.
- i.i.d. trials from a fixed environment distribution. The test does not cover a change of distribution partway through.
- "Near-optimal" is relative to the stated objective (expected sample size plus a power penalty) and the uniform risk budget.
- Hardware comparisons used five or ten fixed initial conditions repeated many times, so the trials are not draws from a broad scene distribution.
- The RSS version and the supplement's proofs were not checked.
