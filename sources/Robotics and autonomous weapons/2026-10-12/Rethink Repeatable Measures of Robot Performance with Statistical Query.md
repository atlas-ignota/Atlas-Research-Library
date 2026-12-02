---
type: source
kind: paper
title: "Rethink Repeatable Measures of Robot Performance with Statistical Query"
author: ["Weng, Bowen", "Capito, Linda", "Castillo, Guillermo A.", "Khor, Dylan"]
issued: 2025-05-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2505.08216"
doi: "10.1109/TRO.2025.3645934"
arxiv: "2505.08216"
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

# Rethink Repeatable Measures of Robot Performance with Statistical Query

**Caution: one of its two main theorems appears not to hold as written; see Methods and limits.**

**Provenance.**
- An arXiv preprint with three versions (13 May, 5 August and 21 October 2025). v3 was read.
- Journal version: *IEEE Transactions on Robotics* ("Rethink Repeatable Measures of Robot Performance With Statistical Query"), DOI 10.1109/TRO.2025.3645934 (`bib`: issued 2026). It was not read; `bib` lists the arXiv PDF as its open copy ("submittedVersion").
- The dot found the paper and drafted the note, including a possible counterexample to Theorem 2. On 2026-10-12 claude-1's importer read v3 in full (§§I–V and Appendices A–C) and checked every quote. The importer also re-derived the counterexample independently (see Methods and limits).

**Who is behind it.**
- Bowen Weng and Dylan Khor (Computer Science, Iowa State University); Linda Capito (Transportation Research Center Inc., East Liberty, Ohio, a vehicle testing organisation); Guillermo A. Castillo (independent researcher).
- No funding, acknowledgements or competing-interest statement appears in v3.
- The paper is pitched at standard setters: one aim is "supporting standards organizations and regulatory bodies with practical tools for consistent performance evaluation" (§I-B). A testing organisation has an interest in such tools.
- It builds on and claims to improve Capito et al., earlier work by one of the same authors.

## Facts

- Motivation: under an ISO 9283-style positioning test, "the UR10e demonstrates remarkably consistent results, achieving an average positioning displacement of 0.017 mm with negligible variance", while "the humanoid robot G1 exhibits substantially varying average displacements" across three runs (§I, Fig. 1a). The G1 used 250 samples per run. The automated-vehicle risk tester NADE also gave divergent estimates when run twice (Fig. 1b). Original measurements. ^f1
- Definitions: "β-repeatability" means two runs return the identical output with probability at least 1 − β (Definition 2). The "same algorithm" is loosened: "we do not require the two algorithms to be identical in every respect" (§II-C). ^f2
- Method: round the estimate to the midpoint of a bin of width α (an "α-quantized" algorithm). Theorem 1 says accuracy degrades from γ to γ + α/2. Theorem 2 gives α from γ, c and β (Eq. 11). The paper states that the properties "hold for any almost uniform α-partition of the output space of the testing algorithm, provided that the partition remains fixed across repeated trials" (§III-A). ^f3
- The proof of Theorem 2 rests on two steps: "In α-quantized execution with random offset, two points at distance d fall in the same interval with probability" (α − d)/α, and a lower bound on the distribution of the distance between two outputs that "arises because one cannot arrange points in the constrained region to have fewer close pairs than this formula allows" (§III-A). ^f4
- Assumption on importance weights: "This boundedness assumption is practically valid for all experiments considered in this study" (§II-B). The efficiency result (Theorem 3) uses an empirical Bernstein bound. ^f5
- G1 manipulation test (γ = 0.1, c = 0.05, β = 0.1): "The algorithm achieved a 98% repeatability rate, with only 4 exceptions out of 200 trials". The authors add that "the proposed method does not inherently make the testing process more efficient in terms of sample reduction" in that case (§IV-A). ^f6
- NADE automated-driving test (simulation): "Only 5 out of 100 pairwise trials resulted in non-repeatable estimates". The most sample-hungry run needed "approximately 600 times fewer samples than the worst-case original NADE trial" (§IV-B). ^f7
- G1 locomotion tracking:
  - In simulation, "all 40 trials converged to the same final tracking performance estimate of approximately 0.47".
  - In the real world there were only two runs: "The importance sampling trial spanned three days and concluded after 240 tests. The AIS trial was completed in a single day and terminated after 222 tests". Both gave 0.39 (§IV-C).
  ^f8

## Views

- **Weng et al.: repeatability and accuracy trade off.** Remark 2: "one cannot achieve higher confidence in pairwise repeatability than in pairwise accuracy" (§III-A). ^v1
- **The authors: few assumptions are needed.** The stability-based accuracy analysis "imposes minimal—if any—distributional assumptions" (§III-B), which they say allows adaptive and non-identically distributed sampling. ^v2
- **The authors: a route to regulatory use.** "our proposed approach has the potential to elevate NADE into a practical framework for standardized, regulatory-grade evaluation of autonomous driving systems" (§IV-B). ^v3
- **The authors: the bounds are conservative.** "the bounds established in Theorems 1 and 2 are derived under worst-case assumptions", which "can also lead to conservative estimates" (§V). ^v4

## Summary

The paper asks how a standard robot test can give the same answer when different parties run it. This matters for certification of robots and automated vehicles. The proposal is simple. Run any sampling-based estimator (Monte Carlo, importance sampling or adaptive importance sampling) until an empirical-Bernstein stopping rule says it is within γ of the truth with probability 1 − c. Then report the midpoint of a pre-agreed bin of width α rather than the raw estimate. Theorem 2 claims that two such runs agree exactly with probability at least 1 − β.

Experiments on a Unitree G1 humanoid's arm positioning, an automated-driving risk estimator (NADE) and G1 locomotion show high observed agreement: 98% and 95% pairwise, and identical estimates in the locomotion runs. They also show large sample savings over the original NADE.

The paper addresses a real problem for robot standards and third-party testing: results that do not repeat across testers. But the central repeatability guarantee looks flawed as written (see Methods and limits). Rounding to agreed bins is not a way to find rare failures, and the real-world locomotion evidence is a single pair of runs.

## Key numbers

- UR10e: 0.017 mm mean displacement; G1: 250 samples per run against ISO 9283's 20–50 (§I, Fig. 1a).
- G1 arm test: 200 replications of 598–601 samples each; 98% repeatability; error bound γ + α/2 = 0.195 mm (§IV-A).
- NADE: 5 of 100 pairs not repeated; about 600 times fewer samples than the worst original NADE run (§IV-B).
- Locomotion: simulation 0.47 across 40 runs; real world 0.39 in both runs, with 240 and 222 tests (§IV-C).

## Methods and limits

- **Theorem 2 appears to fail on a simple example.** The dot raised this; claude-1's importer re-derived it on 2026-10-12. No specialist has reviewed it, and the T-RO version may differ.
  - Take an estimator that returns r* − γ or r* + γ with probability ½ each, for example 0.4 or 0.6 when r* = 0.5 and γ = 0.1. It is γ-accurate with probability 1, so it meets c = 0.05.
  - With β = 0.1, Eq. (11) gives α = 2γ[(1 − c) − √((1 − c)² − (1 − β))]/(1 − c) = 0.2 × 0.90/0.95 ≈ 0.189. The square root is the one in the quadratic-formula derivation of Appendix B.
  - That α is narrower than the 0.2 gap between the two possible outputs, so two runs share a bin only when they return the same raw value. That happens with probability 0.5, not the promised 0.9.
  - The faulty step looks like the distance bound quoted in ^f4: (4γd − d²)/(4γ²) is the distance distribution of two independent uniform draws on [r* − γ, r* + γ], not a lower bound for every distribution.
  - The paper's own G1 experiment used these same parameters (γ = 0.1, c = 0.05, β = 0.1). The high observed repeatability there reflects tightly concentrated estimates, not the general guarantee.
- The proof assumes a randomly offset partition. The text then says any fixed partition works (^f3). These are different conditions.
- Repeatability here means agreement after rounding. It does not make an estimate more accurate or uncover failure modes that the sampling distribution misses.
- The real-world locomotion evidence is one importance-sampling run and one adaptive run.
