---
type: source
kind: paper
title: "SAFE: Multitask Failure Detection for Vision-Language-Action Models"
author: ["Gu, Qiao", "Ju, Yuanliang", "Sun, Shengxiang", "Gilitschenski, Igor", "Nishimura, Haruki", "Itkina, Masha", "Shkurti, Florian"]
issued: 2025-06-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2506.09937"
arxiv: "2506.09937"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SAFE: Multitask Failure Detection for Vision-Language-Action Models

**Provenance.** An arXiv preprint (v1 11 June 2025 per `bib`; the v2 PDF read here is dated 30 October 2025 and marked "NeurIPS 2025 camera ready"). The NeurIPS 2025 version is DOI 10.52202/085713-1337 (`bib` verified, *Advances in Neural Information Processing Systems 38*); it was not read separately. The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib` and read the v2 PDF's main text (§§1–7, Table 1, Figs. 4–6) and the funding statement with `fetch-source`. It checked every quote. The appendix and code were not examined. Lowered from tier 1 to 2.

**Who is behind it.** Qiao Gu, Yuanliang Ju, Shengxiang Sun, Igor Gilitschenski and Florian Shkurti are at the University of Toronto (several also at the Vector Institute). Haruki Nishimura and Masha Itkina are at Toyota Research Institute; both co-wrote [[Can We Detect Failures Without Failure Data - Uncertainty-Aware Runtime Failure Detection for Imitation Learning Policies]], which SAFE uses as a baseline. "The authors were partially supported by the Toyota Research Institute (TRI) and NSERC Discovery Grant." This is a peer-reviewed method paper; the developers ran the experiments.

## Facts

- Supervision: "SAFE is trained on both successful and failed rollouts, and is evaluated on unseen tasks" (Abstract). It reads the VLA's last-layer features, so it needs white-box access, and it "does require deploying the policy and collecting successful and failed rollouts to train the failure detector before it can detect failures" (§6.4). ^f1
- Meaning of "unseen": on LIBERO the authors "adopt the model checkpoints that are finetuned on the LIBERO benchmark", and "3 out of 10 tasks are randomly picked and reserved as unseen tasks" (§5.1). Unseen means held out from the detector, not necessarily from the policy. ^f2
- Discrimination (ROC-AUC on the maximum score over the rollout): across simulation benchmarks, SAFE-MLP averages 81.43 on seen and 78.00 on unseen tasks (SAFE-LSTM 82.26 and 77.04) (Table 1). On real robots, SAFE-MLP scores 86.76 seen and 64.16 unseen with π0-FAST on Franka, and 89.11 seen and 88.42 unseen with OpenVLA on WidowX (Fig. 6a). ^f3
- Real-robot data: on Franka, "We design 13 tasks and collect 30 successful and 30 failed rollouts for each task" (§5.1). That fixes the failure rate at 50% by design. On WidowX, 532 rollouts, "including 244 successful and 288 failed rollouts" (§5.1). ^f4
- Detection time: if the score never crosses the threshold, "T-det becomes 1" (§5.4). Missed failures are therefore counted at the end of the episode, not dropped. ^f5
- Guarantee wording: the paper says that above the band "we can declare a failure with nominal confidence 1 − α", but also that the guarantee is that the false positive rate on successful rollouts "is at most α" (§4.3). For the accuracy–time trade-off, "we use Deval-seen to calibrate the functional CP band Cα and evaluate on Deval-unseen" (§6.2). ^f6
- Overhead: "SAFE-LSTM contains 2.3 million parameters and introduces an additional 0.73 ms of inference time", against 149 ms for π0 (§6.4). Multi-sample baselines such as STAC were tested only in simulation: "we only test STAC in the simulation experiments with 10 sampled actions" (§5.3). ^f7
- Context: "while VLAs achieve success rates of 80–90% on seen tasks, their performance on unseen tasks drops to 30–60% out of the box" (§1). This repeats the OpenVLA, π0 and RT-2 papers the authors cite ([2, 4, 7]); it is not original. ^f8

## Views

- **Gu et al.: VLA internals already encode success and failure.** They "find that they capture high-level knowledge about task success and failure" in a "failure zone" shared across tasks (§1). The evidence is t-SNE plots and the probing results. ^v1
- **The authors: OOD detectors are the wrong tool for generalist robots.** They write that "the assumption that any unseen scenario constitutes a failure is overly restrictive for generalist VLAs" (§2.2). FAIL-Detect's best score "suffers from overfitting to the training tasks" in their multitask setting (§2.2). ^v2
- **The authors: alarms can come early.** Against human-annotated failure times, "SAFE can detect failures with high accuracy in the early stages of rollouts and potentially before the failure happens" (§6.2). This is hedged ("potentially") and shown on simulation curves. ^v3
- **The authors: generalisation is untested beyond manipulation.** They state that "it is not clear how well the failure detectors generalize across embodiments, sim2real or to action-less videos" (§7, Limitations). ^v4

## Summary

SAFE asks whether a generalist robot policy (a vision-language-action model) "knows" when it is failing. The authors train a one- or two-layer MLP or LSTM on the VLA's final hidden states, labelled only by whether each rollout succeeded. They calibrate an alarm threshold with functional conformal prediction on successful rollouts from the training tasks. They test on OpenVLA, π0 and π0-FAST in LIBERO and SimplerEnv simulation and on two real arms, against 17 baselines adapted from LLM uncertainty and robot failure-detection work.

SAFE is best or tied in each setting. Its unseen-task ROC-AUC averages about 78 in simulation, but varies widely on real robots (64 on Franka, 88 on WidowX). It adds under a millisecond per step. Sampling-based detectors need ten action samples, which the authors report makes π0 152% slower and π0-FAST 221% slower (§5.3, footnote).

The important limits are about what the numbers mean. ROC-AUC is discrimination across all thresholds, not a rate of failures caught or prevented. The conformal guarantee bounds false alarms on successful runs like those used for calibration. It does not make an alarm 95% likely to be a real failure; that depends on how common failures are and how sensitive the detector is. The paper's own phrase "nominal confidence 1 − α" invites that misreading. The Franka data is balanced 50/50 by construction, and calibration on seen tasks with testing on unseen tasks strains the exchangeability the guarantee assumes. No stopping, recovery or hand-off behaviour is tested.

## Key numbers

- Simulation ROC-AUC: SAFE-MLP 81.43 seen / 78.00 unseen (Table 1; ^f3).
- Real ROC-AUC, SAFE-MLP unseen: 64.16 (π0-FAST Franka), 88.42 (OpenVLA WidowX) (Fig. 6a; ^f3).
- Franka: 13 tasks × 30 successes + 30 failures; WidowX: 532 rollouts (244 successes, 288 failures) (§5.1; ^f4).
- 0.73 ms added latency, 2.3M parameters (SAFE-LSTM) (§6.4; ^f7).

## Methods and limits

- Base rates: false-alarm control at level α does not give the probability that an alarm is a true failure. That needs the failure rate and the detector's sensitivity. The balanced Franka set (^f4) makes failures far more common than in a well-functioning deployment.
- Exchangeability: the band is calibrated on seen-task successes and applied to unseen tasks (^f6). The guarantee need not hold across tasks.
- Supervised: failures must be collected for training (^f1), unlike [[Can We Detect Failures Without Failure Data - Uncertainty-Aware Runtime Failure Detection for Imitation Learning Policies]] and [[Failure Prediction at Runtime for Generative Robot Policies]].
- Detection only; manipulation only; developer-run; no independent replication. A later preprint reuses SAFE's public Franka data: [[FARM - Reading Failure Signals from the Internal Predictive States of a Frozen Robotic World Model]].
