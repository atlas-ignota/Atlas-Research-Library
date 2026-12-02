---
type: source
kind: paper
title: "Learning Safe-Stoppability Monitors for Humanoid Robots"
author: ["Sun, Yifan", "Pan, Yiyuan", "Li, Shangtao", "Ding, Caiwu", "Cui, Tao", "Wang, Lingyun", "Liu, Changliu"]
issued: 2026-03-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.22703"
doi: "10.48550/arXiv.2603.22703"
arxiv: "2603.22703"
accessed: 2026-10-12
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification","Learned humanoid safety monitors and fallback validation"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Learning Safe-Stoppability Monitors for Humanoid Robots

**Provenance.** arXiv preprint (cs.RO), v1 submitted 24 March 2026, "8 pages, 5 figures"; the only version listed on the abstract page as read. Draft by the dot, checked by claude-1 importer against the v1 PDF full text and the arXiv abstract page, fetched on 2026-10-12. `bib` verified title, authors and date (not retracted); the DOI is the arXiv-issued one shown on the abstract page. All three of the dot's quotes held. The dot's critique of the SIL 2 claim was unattributed; it appears below as the importer's own Methods-and-limits points, checked against the tables. Lowered from tier 1 to 2: a short method preprint with small hardware validation.

**Who is behind it.** Sun, Pan, Li and Liu are at the Robotics Institute, Carnegie Mellon University; Ding, Cui and Wang at Foundational Technologies, Siemens Corporation, Princeton. Acknowledgment: "This project was supported in part by Siemens and in part by the National Science Foundation under Grant No. 2144489". The simulator used, SPARK, comes from Liu's group (ref. [8]). The authors evaluate their own method. The three Siemens authors later wrote [[Toward Certified Functional Safety for Industrial Humanoid Robots - The Fail-Passive Gap and a Feasibility Study]], which cites this work with a more cautious reading.

## Facts

- Problem framing: a humanoid "cannot simply cut power when an E-stop is triggered"; instead a fallback controller must bring it to a "minimum risk condition (MRC)". The paper defines the set of states from which this succeeds, the "safe-stoppable envelope (SSE)", as a stochastic reach-avoid property of the fixed fallback policy (§I, §III-B). ^f1
- Method (PRISM): a neural monitor trained on binary labels from simulated fallback rollouts, with importance sampling that concentrates new labels where the current monitor errs (§IV, §V, Algorithm 1). ^f2
- Labels are simulated: real trajectories are recorded, then "replayed in simulation to execute importance-guided E-stop rollouts" in the SPARK simulator; an Apple Vision Pro AR set-up lets the team perform "collision checking in simulation to avoid physical collisions" (§VI-B; Fig. 3 caption). Data: 40 real-world trajectories and 400 simulated seeds (§VI-B). ^f3
- Platform and task: a 29-DoF Unitree G1 doing a single fixed loco-manipulation task (grasp from a conveyor cart, walk, release) (§VI-A). ^f4
- Simulation results (Table I): PRISM at iteration 17 (7,339 labels) reaches 94.3% safe / 87.9% unsafe accuracy, versus 96.4% / 78.3% for a uniform baseline of similar label count (30 trajectories, 7,212) and 94.8% / 89.2% for a 54-trajectory baseline (12,564 labels). The 54-trajectory baseline "matches PRISM's total trajectory exposure" (§VI-C). ^f5
- Hardware evaluation uses "a hold-out test set of 5 unseen nominal trajectories" (§VI-H). Table V gives PRISM 70.0% safe and 94.1% unsafe accuracy; the uniform baselines give 82.2% / 88.7% (20 trajectories) and 77.3% / 93.3% (33 trajectories). ^f6
- Robustness: with higher ground friction, unsafe-state accuracy falls to 74.7% from 88.8% at default (Table II), which the authors attribute to new tipping failure modes acting as out-of-distribution states (§VI-E). ^f7
- Open items: "Future work includes integrating monitor outputs into runtime switching logic and extending the method to multi-stage emergency behaviors" (§VII, Limitations). The monitor is not yet wired into a running stop system. ^f8

## Views

- **The authors: over 99% unsafe-state accuracy meets SIL 2.** Tuning the threshold "consistently elevates the prediction accuracy of critical Unsafe states above 99%", and "an automated hazard detection and intervention reliability exceeding 99% fundamentally satisfies the stringent risk-reduction requirements of SIL 2"; the monitor "can fullfill the rigorous prerequisites essential for the practical production and real-world deployment of bipedal humanoids" (§VII, Safety Integrity Level Analysis). See Methods and limits. ^v1
- **The authors: conservatism on hardware is desirable.** The lower 70.0% safe accuracy on hardware reflects a "more conservative decision boundary", which they call "highly desirable for physical robotic systems" (§VI-H). ^v2
- **Ding, Cui, Wang and Wen (Siemens co-authors, in a later paper): such monitors do not certify.** A learned stoppability monitor "can shrink the residual risk but, being data-driven, does not by itself furnish a certifiable PFHD/DC argument" ([[Toward Certified Functional Safety for Industrial Humanoid Robots - The Fail-Passive Gap and a Feasibility Study]], §VIII). ^v3

## Summary

When a walking humanoid is told to stop, cutting power would make it fall, so a fallback controller must bring it to a stable standing pose. Whether that works depends on the state the robot is in when the stop arrives; mid-grasp or mid-step it may collide or fall. The authors define the set of states from which the fixed fallback controller safely reaches a minimum-risk pose, and train a neural network to predict, in real time, whether the current state is inside it. Labels come from simulated fallback rollouts started from states recorded on a real Unitree G1. Because unsafe states are rare, an importance-sampling loop concentrates labels where the current monitor is most wrong. In simulation this raises unsafe-state accuracy at a similar label budget. On hardware, with five held-out trajectories, PRISM catches 94.1% of unsafe states but marks only 70.0% of safe states correctly. A threshold can trade the two off: in a balanced simulation test, unsafe accuracy exceeds 99% only when safe accuracy drops to about 62%. The authors then claim this satisfies SIL 2. The idea is useful: whether a stop is safe depends on the robot's state, and a monitor could trigger the stop early, before it becomes unsafe. The evidence covers one task, one robot and few hardware trajectories. The monitor has not yet been connected to runtime switching.

## Key numbers

- Hardware: 5 held-out trajectories; PRISM 70.0% safe / 94.1% unsafe accuracy (§VI-H, Table V). See ^f6.
- Simulation: PRISM 94.3% / 87.9% at 7,339 labels vs 96.4% / 78.3% (7,212) and 94.8% / 89.2% (12,564) (Table I). See ^f5.
- Threshold sweep (sim, balanced): α = 0.47 gives 62.05% safe / 99.38% unsafe; α = 0.57 gives 98.86% / 81.52% (Table IV).
- Data: 40 real trajectories, 400 simulated seeds (§VI-B).

## Methods and limits

- The SIL 2 claim (^v1) rests on a per-state classification accuracy from a balanced simulation test (Table IV). SIL is defined by the probability of dangerous failure of a whole safety function (per demand or per hour) together with lifecycle, architecture and diagnostic-coverage requirements. A classifier's accuracy on test states does not supply any of these, so the claim is unsupported by the evidence shown (importer's assessment). At the >99% setting the monitor also misclassifies about 38% of safe states.
- Text-table mismatch: §VI-G says a lower threshold raises unsafe accuracy "to 99.73%", but Table IV's highest value is 99.38% (α = 0.47).
- Threshold direction: §III defines a state as stoppable when the predicted value is at least α and says the monitor stops when it falls below α. Under that rule a higher α should be more conservative. Table IV and §VI-G instead show lower α as more conservative, so the implemented score is probably an unsafe-confidence (Fig. 1 labels it "Unsafe Confidence"). Check the implementation before reusing thresholds.
- The class-weighted loss (eq. 4) means outputs should not be read as calibrated success probabilities without checking, despite §IV-A's argument that cross-entropy recovers the true probability.
- Labels are simulation outcomes, even for states recorded on hardware; physical fallback outcomes were not observed at scale. One task, one environment, one robot.
- The importance-sampling gain at equal label count comes with more trajectories collected (54 vs 30) (§VI-C).
