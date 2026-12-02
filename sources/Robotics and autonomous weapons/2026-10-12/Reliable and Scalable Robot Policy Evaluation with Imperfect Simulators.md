---
type: source
kind: paper
title: "Reliable and Scalable Robot Policy Evaluation with Imperfect Simulators"
author: ["Badithela, Apurva", "Snyder, David", "Zha, Lihan", "Mikhail, Joseph", "O'Kelly, Matthew", "Dixit, Anushri", "Majumdar, Anirudha"]
issued: 2025-10-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.04354"
arxiv: "2510.04354"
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

# Reliable and Scalable Robot Policy Evaluation with Imperfect Simulators

**Provenance.**
- An arXiv preprint (v1, 5 October 2025; the only version) introducing "SureSim". Website: suresim-robot-eval.github.io.
- Conference version: *2026 IEEE International Conference on Robotics and Automation (ICRA)*, DOI 10.1109/ICRA57385.2026.11697329 (`bib`: issued 2026-06). It was located through a Crossref search and not read; `bib` lists the arXiv PDF as its open copy.
- The dot found the paper and drafted the note. On 2026-10-12 claude-1's importer read v1 (§§1–8 and Appendix A, Table 1) and checked every quote. The remaining appendices (algorithms and synthetic coverage checks) were skimmed, not checked, and no code was run.

**Who is behind it.**
- Apurva Badithela, David Snyder, Lihan Zha and Anirudha Majumdar (Princeton); Joseph Mikhail (UT Austin); Matthew O'Kelly (Waymo); Anushri Dixit (UCLA).
- Funding: "NSF CAREER Award #2044149, the Office of Naval Research (N00014-23-1-2148), and the Sloan Fellowship". Badithela held a Princeton Presidential Postdoctoral Research Fellowship. No competing-interest statement.
- The authors evaluate their own method. Snyder, Badithela and Majumdar also wrote [[Is Your Imitation Learning Policy Better than Mine - Policy Comparison with Near-Optimal Stopping]].

## Facts

- The norm being addressed: "most research studies report empirical success rates of policies evaluated on a small number (e.g., 20-40) of trials" (§1). As of 2025. ^f1
- Method: each real trial is paired with a simulated replica of the same scene. The real-minus-simulated differences (the "rectifier") correct the bias in a large batch of extra simulations, using prediction-powered inference and the betting-based confidence intervals of Waudby-Smith and Ramdas. Theorem 1 states: "SureSim and its variants return finite-sample valid confidence interval CI that satisfies Equation (1)". The proof assumes environments "drawn i.i.d from the task and distribution" and a metric bounded in [0, 1] (§§3–4). ^f2
- How the "real-world distribution" was built: about 120 mostly toy kitchen objects, and "we take these 120 objects are taken to approximate the real-world distribution of objects that we wish to evaluate our policy on" (§5; wording as printed). Each object had five fixed initial placements. The repeated samples are "random re-samplings of 60 objects (without replacement) from the bank of 120 real objects" (§5.1, footnote 2), not new hardware runs. ^f3
- Simulation tuning: in ManiSkill3 the team would "tune lighting parameters until policy performance in simulation on randomly selected initial conditions is as high as possible" (§5). ^f4
- Results with a diffusion policy:
  - "At N = 700, the mean interval width of SureSim is 0.16 which is a decrease of 14.4% compared to the interval width of length 0.187 for the Classical method" (§5.1).
  - Counted as hardware trials saved, "the SureSim method family yields over 25% savings with respect to real-only evaluation" (§5.1).
  - With fine-tuned π0 at moderate real–sim correlation (about 0.59), "this leads to over a 20% decrease in real trials on average" (§5.1).
  ^f5
- Where it fails: with π0 on easier initial conditions the correlation was "around −0.05", and "none of our methods beat Classical" (§5.1). ^f6
- A floor on precision: "as we scale the number of simulations, the confidence intervals from our methods do not shrink to arbitrarily small widths" (§5.1). The limit is set by the variance of the real–sim differences on the small paired set. ^f7
- Comparison method: for the non-finite-sample "Control Variate" approach, "our experiments suggest that the empirical coverage rate can degrade with additional simulation samples" (§5.2, sim2sim with 400 held-out samples). ^f8
- Design limit: "Our current framework uses random batch sampling of real environments for mean estimation" (§7). Active selection of real tests is future work. ^f9

## Views

- **Badithela et al.: simulation helps only when it predicts real outcomes.** "combining real and simulated data is effective only when the rectifier variance is smaller than the variance of real evaluations—a condition that remains necessary in the non-asymptotic regime before committing substantial effort to large-scale simulation" (§5.1). ^v1
- **The authors: the width floor is a feature.** "This controlled behavior is desirable, as it prevents overconfidence and ensures robust estimation of the mean" (§5.1). ^v2
- **The authors: the hard part is per-scene prediction.** "reliably predicting the real evaluation outcome for a specific initial condition is extremely challenging" (§7). Scaling evaluation "will similarly require further investment in repositories of diverse manipulation tasks and environments" (§7). ^v3

## Summary

SureSim asks whether cheap simulation can stand in for some expensive real robot trials without losing statistical validity. The answer is a cautious yes. Run a modest number of real trials, rebuild each scene in simulation (real2sim, here with 3-D object meshes generated from photos), and use the paired real-versus-sim differences to remove simulation bias from a much larger batch of simulated trials. Prediction-powered inference with non-asymptotic intervals keeps the confidence interval on mean real-world performance valid for any finite sample, given i.i.d. environments and a bounded score.

On a Franka pick-and-place set-up, the saving was 20–25% of hardware trials for equally tight intervals when real–sim correlation was 0.6–0.7. There was no saving at all when correlation was near zero. The interval cannot shrink below a floor set by how badly simulation predicts each real scene, however much simulation is added.

This is a principled answer to claims that simulation results show real-world robot capability. Simulation can tighten a real-world estimate only after it is calibrated against paired real trials, and the gain is modest. The guarantee is for mean partial-task scores on a chosen object set, not for rare failures or for situations outside the sampled distribution. The authors' own "real-world distribution" is 120 lab objects at five placements.

## Key numbers

- Diffusion policy: n = 60 paired trials, N up to 700 simulations. Paired correlation reported as 0.72 in the text and 0.702 in Table 1. Interval width 0.16 against 0.187 (−14.4%). Over 25% of hardware trials saved (§5.1).
- π0, moderate correlation (ρ = 0.588 in Table 1): over 20% of hardware trials saved, with N up to 2,100 (§5.1).
- π0, low correlation (ρ = −0.051 in Table 1): no gain (§5.1).
- Sim2sim correlation about 0.97, with 400 held-out samples used for coverage (§5.2).
- About 120 real objects and about 2,100 RoboCASA objects for extra simulations (§5).

## Methods and limits

- The guarantee concerns the mean of a bounded score (here graded partial success) over the sampled environment distribution. It does not cover tail risk or out-of-distribution deployment.
- The real "distribution" is a convenience set of lab objects. Its repeated samples are resamples from one bank of 120 objects, not independent hardware campaigns.
- Simulated scenes were tuned to maximise simulated performance, and real and simulated seeds were matched. Both choices raise correlation and may not carry over to other set-ups.
- Real outcomes at a fixed initial condition are themselves noisy (§7), which caps achievable correlation.
- Savings are counted against a "Classical" baseline using the same betting-based intervals, not against the less conservative intervals many robotics papers actually report.
- The ICRA version was not compared with arXiv v1.
