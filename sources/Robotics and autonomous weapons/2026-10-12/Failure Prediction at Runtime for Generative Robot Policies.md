---
type: source
kind: paper
title: "Failure Prediction at Runtime for Generative Robot Policies"
author: ["Römer, Ralf", "Kobras, Adrian", "Worbis, Luca", "Schoellig, Angela P."]
issued: 2025-10-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2510.09459"
arxiv: "2510.09459"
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

# Failure Prediction at Runtime for Generative Robot Policies (FIPER)

**Provenance.** An arXiv preprint (v1 10 October 2025 per `bib`; the v2 PDF read here is dated 13 October 2025). The arXiv comments say "Accepted to NeurIPS 2025". The proceedings version is DOI 10.52202/085713-0260 (`bib` verified, *Advances in Neural Information Processing Systems 38*); it was not read separately. The method is called FIPER. The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib` and read the v2 PDF's main text (§§1–7, Tables 1–2) and acknowledgements with `fetch-source`. It checked every quote. The appendices (including the proof of Proposition 1) and the code were not examined.

**Who is behind it.** Ralf Römer, Adrian Kobras, Luca Worbis and Angela P. Schoellig are at the Technical University of Munich (Learning Systems and Robotics Lab, MIRMI); Schoellig is also with the Robotics Institute Germany and the Munich Center for Machine Learning. Funding is public: the German Research Foundation (research group ConVeY, GRK 2428) and the Robotics Institute Germany, "funded by BMFTR grant 16ME0997K" (Acknowledgements). The authors evaluate their own method against reimplemented baselines.

## Facts

- Design: FIPER flags a rollout only when an observation-novelty score (RND-OE) and an action-chunk entropy score (ACE) both exceed their thresholds. "FIPER combines their outputs with a logical conjunction" (§4.3). With the time-varying threshold, the AND rule keeps TNR at 0.65, against 0.05 for OR (Table 2). ^f1
- Guarantee scope: "Proposition 1 quantifies the ability of FIPER to recognize successes as such, not failures" (§4.3). It covers the CP band and CP constant thresholds: "Proposition 1 also applies to the CP constant but not to the time-varying threshold" (§4.3). Training and calibration data "would need to be disjoint for Proposition 1 to hold rigorously. However, setting DID = Dc worked well in our experiments, so we collect only one rollout dataset" (Remark 1). ^f2
- The headline configuration is the one outside the guarantee. "FIPER obtains the highest TWA of 0.65 and accuracy of 0.78, and a lower DT of 0.30 than the baselines" (§6, Table 1). These values match the AND rule with the time-varying threshold in Table 2, which also gives TPR 0.91 and TNR 0.65. The guaranteed CP-band variant has accuracy 0.78, TPR 0.72 and TNR 0.84 (Table 2). ^f3
- Tuning: window size and threshold type were chosen as the ones "that achieve the highest TWA across all environments", and results are averaged over calibration quantiles from 0.90 to 0.99 (§5). There is no separate tuning set. ^f4
- Detection time is "calculated only for failed rollouts correctly flagged as Fail" (§5). ^f5
- Calibration size: "We use M = 50 successful rollouts for the three simulation environments and M = 10 for the two real-world tasks" (§5). The PushT and PushChair data come from Sentinel ("We use the data from Sentinel", §5). ^f6
- Not best everywhere: on per-task accuracy, PCA-kmeans beats FIPER on Stacking (0.75 vs 0.73) and logpZO on Sorting (0.67 vs 0.66) (Table 1). ^f7

## Views

- **Römer et al.: real failures show two signals at once.** Their premise is that "actual failures coincide with two indicators": repeated observation novelty and prolonged action uncertainty (§1). They read the AND rule's high TNR plus 91% TPR as support (§6). ^v1
- **The authors: VLM monitors are too late.** "VLM-based methods only raise alarms after errors manifest, providing no foresight about impending failure" (§1). This is aimed at [[Unpacking Failure Modes of Generative Policies - Runtime Monitoring of Consistency and Progress]]. ^v2
- **The authors: where people are at risk, prefer the sensitive variant.** The OR variant suits very low detection time and high TPR, which "may be particularly desirable if failures could directly endanger people or cause damage to expensive items" (§6). ^v3
- **The authors: accuracy alone rewards waiting.** Waiting to the end "likely results in high accuracy, but is not suitable for predicting failures before they occur", so they propose timestep-wise accuracy (TWA), which discounts late detections (§5). ^v4

## Summary

FIPER aims to predict, not just detect, failures of diffusion and flow-matching imitation-learning policies without any failure data. It combines two scores, both calibrated on a few successful rollouts. The first is random network distillation in the policy's observation-embedding space, summed over a sliding window. The second is the entropy of sampled action chunks, which is meant to separate genuine uncertainty from the policy's normal choice among discrete options. An alarm needs both to fire. The authors also propose a metric, TWA, that rewards correct early warnings over late ones.

Across three simulated and two real tasks, FIPER has the best average TWA (0.65) and accuracy (0.78). The baselines are FAIL-Detect's logpZO, Sentinel's STAC, PCA-kmeans and an RND action baseline. Its detection time (0.30 of the episode) is the earliest among methods that discriminate reasonably; PCA-kmeans is faster but flagged in Table 1 for TPR or TNR below 0.4. It is not best on every task, and it requires sampling a batch of actions each step.

Three things limit how far the numbers carry. The headline uses a threshold type the paper's own guarantee excludes; the guaranteed version catches fewer failures (TPR 0.72). Hyperparameters were picked on the evaluation environments. Training and calibration reuse the same rollouts, which the authors say breaks rigour. "Earlier" here means earlier within an episode, not demonstrated warning time before irreversible harm, and no intervention follows the alarm.

## Key numbers

- Average across five environments: TWA 0.65, accuracy 0.78, DT 0.30 (Table 1; ^f3).
- AND + time-varying: TPR 0.91, TNR 0.65; AND + CP band: TPR 0.72, TNR 0.84; OR + time-varying: TNR 0.05 (Table 2; ^f1, ^f3).
- Calibration: M = 50 (simulation), M = 10 (real) (§5; ^f6).
- The text says "An overall TPR of 0.92" (§6), against 0.91 in Table 2; a small discrepancy the paper does not explain.

## Methods and limits

- Guarantee and headline diverge (^f2, ^f3). Treat the calibrated false-alarm claim as applying only to the CP-band and CP-constant variants.
- Selection on test environments and averaging over quantiles (^f4): no single pre-specified deployment threshold is evaluated.
- Real-world calibration with 10 successes; the same rollouts are used for training and calibration (^f2, ^f6).
- "We consider only single-task vision-based IL policies in this work" (§7). Developer-run; no independent replication. Compare [[Can We Detect Failures Without Failure Data - Uncertainty-Aware Runtime Failure Detection for Imitation Learning Policies]] and [[SAFE - Multitask Failure Detection for Vision-Language-Action Models]].
