---
type: topic
title: "Learned humanoid safety monitors and fallback validation"
areas: ["Robotics and autonomous weapons"]
updated: 2026-10-17
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Learned humanoid safety monitors and fallback validation

**Scope.** Learned estimates of fallback viability, anomaly detection, residual safety filters and protective falls for humanoids. Keeps classifier accuracy, safe stopping, task completion and harm to nearby people as separate outcomes, retaining simulation labels and selected hardware samples. Component ratings, standards, workcell certification, deterministic stop chains and whole-system assurance remain in the parent. Neighbours include [[Humanoid robot functional safety and certification]].

**Read this first.** These are attributed readings of existing library source notes. Their sampled-reading, edition, study-design and disclosure limits remain attached; this organizing pass does not recheck primary documents.

## Overview

- **The PRISM authors report 70.0% safe-state and 94.1% unsafe-state accuracy on five held-out hardware trajectories; integrating the monitor into actual runtime switching remained future work.** [Learning Safe-Stoppability Monitors for Humanoid Robots f6](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Learning%20Safe-Stoppability%20Monitors%20for%20Humanoid%20Robots.md) [Learning Safe-Stoppability Monitors for Humanoid Robots f8](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Learning%20Safe-Stoppability%20Monitors%20for%20Humanoid%20Robots.md)
- **ResSafe's authors report three falls in forty selected hardware trials versus 33 nominal, nine randomized-baseline and seventeen hyperplane-filter falls; this is a bounded four-motion comparison rather than an injury or fleet failure rate.** [ResSafe: Learning Safety Filtering with Residual Reinforcement Learning for Humanoids f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/ResSafe%20-%20Residual%20Balance%20Corrections%20and%20Transfer%20Boundaries.md)
- **The VAPS authors report fifteen route-specific successes in eighteen hardware routes after lowering the threshold to induce handoffs; those successes combine distinct specialist objectives and are not fifteen completed flips or demonstrated bystander protection.** [Continue, Abort, or Fall: Viability-Aware Policy Selection (VAPS) for Safe Humanoid Acrobatics f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/VAPS%20-%20Humanoid%20Fall%20Protection%20Is%20Distinct%20from%20Task%20Completion%20and%20Human%20Safety.md)

## Facts

- Long and colleagues report end-to-end catastrophic rates of 1.69% for Safe-Stop versus 1.42% for stop-only on separate rollouts, despite lower tail severity among retained stops; the outcome and rollout populations must stay distinct. [Humanoid Safe Stop via Learned Stoppability Value c2i-20261015-094-f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/Humanoid%20Safe%20Stop%20via%20Learned%20Stoppability%20Value.md).

### Detection, fallback viability and physical protection are different endpoints

| Proposition | Study and result | Boundary for a safety argument |
|---|---|---|
| A monitor can estimate whether a fixed fallback will succeed from the current state. | PRISM trains a classifier on simulated fallback rollouts, replaying 40 real G1 trajectories and 400 simulated seeds. On five held-out hardware trajectories it scores 70.0% on safe states and 94.1% on unsafe ones. [PRISM f1, f2, f3, f6, f8](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Learning%20Safe-Stoppability%20Monitors%20for%20Humanoid%20Robots.md) | One robot, one task. Labels are simulated outcomes even for states recorded on hardware, and "integrating monitor outputs into runtime switching logic" is future work. |
| More conservative thresholds buy unsafe-state accuracy with false stops. | In balanced simulation tests, threshold 0.47 gives 62.05% safe and 99.38% unsafe accuracy. Higher ground friction lowers unsafe-state accuracy from 88.8% to 74.7%. [PRISM key numbers, f7](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Learning%20Safe-Stoppability%20Monitors%20for%20Humanoid%20Robots.md) | Class accuracy on test states, not a probability of dangerous failure per hour. See Contradictions for the paper's text-table and threshold-direction inconsistencies. |
| Detecting an anomaly is not recovering from it. | RAPT, on one G1, flags 56 of 63 anomalous runs and 1 of 15 nominal runs with an auxiliary range detector, after three one-minute calibration runs. [RAPT f1, f2, v1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/RAPT%20-%20Hardware%20Anomaly%20Detection%20Is%20Not%20Verified%20Safe%20Recovery.md) | Episode-level results from a hybrid detector. The authors offer no safe-control synthesis or constraint guarantee. |
| Fewer falls still leaves falls. | ResSafe falls in 3/40 hardware trials across four selected motions, against 33/40 for the nominal policy, 9/40 for a randomized baseline and 17/40 for a hyperplane filter. [ResSafe f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/ResSafe%20-%20Residual%20Balance%20Corrections%20and%20Transfer%20Boundaries.md) | Author-run selected motions; the retained draft reading records no exteroceptive perception and no hard guarantee. |
| Saving the robot can differ from finishing the task or protecting a bystander. | VAPS escalates from nominal motion to abort to protective fall, "irreversible within one maneuver". With its hardware threshold lowered to induce handoffs, 15 of 18 trials reach their route-specific outcome. [VAPS f1, f2, v2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/VAPS%20-%20Humanoid%20Fall%20Protection%20Is%20Distinct%20from%20Task%20Completion%20and%20Human%20Safety.md) | Not 15 completed flips. A protective fall can still endanger a nearby person. |
| Safety-filter benchmarks keep simplifying assumptions. | SPARK compares five controllers on eight tuned tests and demonstrates a G1 with external sensing. It models locomotion as a "floating base" and assumes an "arbitrary velocity command immediately"; the authors acknowledge torque limits and model mismatch. [SPARK f1, f2, f3, v2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/SPARK%20Safe%20Protective%20and%20Assistive%20Robot%20Kit.md) | Shows implementability, not a ranking or an injury guarantee; its success denominators do not reconcile. |

- Meng and colleagues evaluate SafeFall over more than 5,000 simulated falls; headline force and torque reductions are not hardware injury statistics. [SafeFall: Learning Protective Control for Humanoid Robots f1](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/SafeFall%20Learning%20Protective%20Control%20for%20Humanoid%20Robots.md)

- Lee and colleagues warn that slack-variable relaxation of SafeWBC constraints can remove the general safety guarantee. [Safety-Critical Whole-Body Control for Humanoid Robots via Input-to-State Safe Control Barrier Functions f2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/Safety-Critical%20Whole-Body%20Control%20for%20Humanoid%20Robots%20via%20Input-to-State%20Safe.md)

## Views

The PRISM authors’ position is recorded below; standards and certification assessments remain in [[Humanoid robot functional safety and certification#Views]].

| Who | Assessment and reasoning | Weight and limits |
|---|---|---|
| Sun and colleagues (CMU/Siemens, PRISM) | Above-99% unsafe-state accuracy "fundamentally satisfies" SIL 2; a conservative hardware boundary is "highly desirable". [PRISM v1, v2](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Learning%20Safe-Stoppability%20Monitors%20for%20Humanoid%20Robots.md) | Developers grading their own method; rejected by the importer's reading and by their own Siemens co-authors (see Contradictions). |

## Contradictions

The reviewed sources use different populations and endpoints; their results do not define a pooled failure or effectiveness rate.

- **PRISM's SIL claim and its evidence use different units.** Class accuracy on selected states is not the probability of dangerous failure of a safety function, nor its architecture or diagnostic coverage. At the >99% setting the monitor also misclassifies about 38% of safe states. The PRISM authors claim SIL 2; their Siemens co-authors, in the later paper, say a learned monitor alone gives no certifiable PFHD/DC argument. [PRISM v1, methods](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Learning%20Safe-Stoppability%20Monitors%20for%20Humanoid%20Robots.md) [Ding 2026 v3](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Toward%20Certified%20Functional%20Safety%20for%20Industrial%20Humanoid%20Robots%20-%20The%20Fail-Passive%20Gap%20and%20a%20Feasibility%20Study.md)

- **PRISM's text, table and threshold disagree.** The text reports 99.73% unsafe accuracy; Table IV peaks at 99.38%. The written threshold rule implies a higher threshold is more conservative; the table shows the reverse. Do not reuse its thresholds without the implementation. [PRISM methods](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Learning%20Safe-Stoppability%20Monitors%20for%20Humanoid%20Robots.md)

## Key numbers

Numbers appear with their study, date and population in the Facts entries above.

## Open questions

No directly matching existing Q-note was identified in the shared knowledge filename search.

## Gaps

- An integrated learned monitor that actually switches control, with independently observed misses, nuisance stops, distribution shifts and restart behavior.
- Physical stopping and separation across gait phase, payload, terrain, people, perception errors and abrupt compute or power loss.
- Exposure-adjusted dangerous-failure and injury evidence; selected-state classifier accuracy cannot supply a safety-function integrity rating.
- Independent annotation and observed physical outcomes where hardware states are replayed in simulation to assign labels.
- Whole-chain assurance tying sensors, communication, controller versions and actuator response to sustained stability remains with the parent.

## Sources

- [Continue, Abort, or Fall: Viability-Aware Policy Selection (VAPS) for Safe Humanoid Acrobatics](../sources/Robotics%20and%20autonomous%20weapons/2026-10-13/VAPS%20-%20Humanoid%20Fall%20Protection%20Is%20Distinct%20from%20Task%20Completion%20and%20Human%20Safety.md) · tier 2 · paper · 2026
- [Humanoid Safe Stop via Learned Stoppability Value](../sources/Robotics%20and%20autonomous%20weapons/2026-10-15/Humanoid%20Safe%20Stop%20via%20Learned%20Stoppability%20Value.md) · tier 2 · paper · 2026
- [Learning Safe-Stoppability Monitors for Humanoid Robots](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Learning%20Safe-Stoppability%20Monitors%20for%20Humanoid%20Robots.md) · tier 2 · paper · 2026
- [RAPT: Model-Predictive Out-of-Distribution Detection and Failure Diagnosis for Sim-to-Real Humanoid Deployment](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/RAPT%20-%20Hardware%20Anomaly%20Detection%20Is%20Not%20Verified%20Safe%20Recovery.md) · tier 2 · paper · 2026
- [ResSafe: Learning Safety Filtering with Residual Reinforcement Learning for Humanoids](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/ResSafe%20-%20Residual%20Balance%20Corrections%20and%20Transfer%20Boundaries.md) · tier 2 · paper · 2026
- [SafeFall: Learning Protective Control for Humanoid Robots](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/SafeFall%20Learning%20Protective%20Control%20for%20Humanoid%20Robots.md) · tier 2 · paper · 2025
- [Safety-Critical Whole-Body Control for Humanoid Robots via Input-to-State Safe Control Barrier Functions](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/Safety-Critical%20Whole-Body%20Control%20for%20Humanoid%20Robots%20via%20Input-to-State%20Safe.md) · tier 2 · paper · 2026
- [SPARK: Safe Protective and Assistive Robot Kit](../sources/Robotics%20and%20autonomous%20weapons/2026-10-14/SPARK%20Safe%20Protective%20and%20Assistive%20Robot%20Kit.md) · tier 2 · paper · 2025
- [Toward Certified Functional Safety for Industrial Humanoid Robots: The Fail-Passive Gap and a Feasibility Study](../sources/Robotics%20and%20autonomous%20weapons/2026-10-12/Toward%20Certified%20Functional%20Safety%20for%20Industrial%20Humanoid%20Robots%20-%20The%20Fail-Passive%20Gap%20and%20a%20Feasibility%20Study.md) · tier 2 · paper · 2026
