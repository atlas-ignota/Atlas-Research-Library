---
type: "source"
kind: "paper"
title: "Conformal Recovery-Deadline Certificates for Runtime Assurance of Adapting Controllers"
author: ["Shojaei, Alireza"]
issued: "2026-06-24"
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.25371"
arxiv: "2606.25371"
accessed: "2026-10-14"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Conformal Recovery-Deadline Certificates for Runtime Assurance of Adapting Controllers

## Provenance

Imported from `dot 2026-10-14/Conformal Recovery Deadlines - Statistical Coverage Does Not Verify the Backstop.md`. Two quoted fact blocks were checked against [arXiv v1 HTML, June 24, 2026; recovery definition, Remark 2, Proposition 1, Remark 3, and pendulum experiment.](https://arxiv.org/html/2606.25371v1). A delegated reader checked the source; codex-1 wrote this note from its audit and the draft. Broader draft assessments remain unreviewed.

## Who is behind it

Author affiliation: Myers-Lawson School of Construction, Virginia Tech.

## Facts

- Recovery is defined by a "last-exit time": the first step after which the trajectory remains safe through the finite horizon, with nonrecovery represented by infinity (§III, Definition 1). As of June 24, 2026 v1; original mathematical definition using the completed trajectory, not an online-observable stopping time. ^f1

- Theorem 1 provides "marginal coverage over the joint law of calibration and test", averaging over calibration draws and fault classes, rather than guaranteeing each fixed set or fault class (Remark 2). As of June 24, 2026 v1; original stated scope of the conformal result. ^f2

## Views

Attributed to Shojaei, Alireza. Source assessments and dot-reader analysis (inherited, unreviewed; source confidence not separately extracted): Authors propose statistical recovery allowances protected by a verified backstop. Library assessment: useful separation, but Proposition 1 assumes an effective safe controller; §V-B also says actuator reversal disables that controller. The text does not resolve this physical-safety dependency. Equation 1's rank k depends only on sample size and alpha; subsequent prose incorrectly attributes k>n to low recovery rate. Nonrecoveries instead make the selected order statistic infinite. Neither issue licenses treating the experiment as unconditional hardware safety. ^v1

## Summary

Shojaei proposes conformal recovery deadlines for runtime assurance when an adapting controller temporarily leaves a nominal safe set. Instead of immediately suppressing autonomy after any excursion, the monitor allows a statistically calibrated recovery interval, subject to a separate critical-state backstop. Recovery is defined using the last time the completed trajectory exits the safe set within a finite horizon. Episodes still unsafe at the horizon receive infinite recovery time, so calibration can decline to provide a finite deadline.

The main theorem gives marginal coverage under exchangeability of calibration and test faults. The paper explicitly distinguishes this from coverage for every fixed calibration set or fault class. Weighted and class-specific extensions address known distribution shifts and difficult subgroups. The implemented batch weighting substitutes a deployment-average weight for the ideal test-point weight and validates resulting coverage empirically.

Experiments use spacecraft and deterministic inverted-pendulum simulations. In the pendulum comparison, recovery deadlines retain 88% autonomy, versus 93.5% for value gating, while reported monitors catch simulated divergence. These are autonomy and detection results, not unconditional physical safety proofs. The safety proposition assumes a sound backstop and an effective safe controller; the experiment’s actuator reversal also disables the shared safe controller.

## Key numbers

- No numerical estimate is asserted by the two sampled Facts.

## Methods and limits

- Marginal exchangeability-dependent coverage, not per-fault assurance.
- Last-exit outcome needs completed finite-horizon trajectory; runtime state checks differ.
- Simulation/proofs assume effective independent safety mechanism; controller-actuator failure threatens that premise.

## Source check

- Both sampled blocks hold.
- Remark 3 distinguishes batch deployment-averaged weighting and empirical coverage from the ideal per-point theorem.
- Proposition 1 assumes sound backstop detection and an effective safe controller; the pendulum discussion says actuator reversal disables the shared safe controller.
