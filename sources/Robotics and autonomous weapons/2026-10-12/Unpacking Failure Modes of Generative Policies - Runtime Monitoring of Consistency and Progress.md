---
type: source
kind: paper
title: "Unpacking Failure Modes of Generative Policies: Runtime Monitoring of Consistency and Progress"
author: ["Agia, Christopher", "Sinha, Rohan", "Yang, Jingyun", "Cao, Zi-ang", "Antonova, Rika", "Pavone, Marco", "Bohg, Jeannette"]
issued: 2024-10-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2410.04640"
arxiv: "2410.04640"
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

# Unpacking Failure Modes of Generative Policies (Sentinel)

**Provenance.** An arXiv preprint (v1 6 October 2024 per `bib`; the v2 PDF read here is dated 10 October 2024). The arXiv comments say it was "Accepted to the Conference on Robot Learning (CoRL) 2024". Later papers cite it as PMLR vol. 270, pp. 689–723; that version was not read. The system is called Sentinel and its consistency detector STAC. The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib` and read the v2 PDF with `fetch-source`: main text, Tables 1–2, Appendix C.2 (Tables 6–7) and Appendix D. It checked every quote. Other appendices and the code were not examined. Lowered from tier 1 to 2.

**Who is behind it.** Christopher Agia, Rohan Sinha, Jingyun Yang, Zi-ang Cao, Rika Antonova, Marco Pavone and Jeannette Bohg are at Stanford; Pavone is also at NVIDIA Research. "Toyota Research Institute, Toshiba, and the Stanford Institute for Human-Centered Artificial Intelligence provided funds to support this work"; Blue Origin and NASA's University Leadership Initiative also supported it (Acknowledgments). The authors evaluate their own method. The VLM monitors are commercial APIs (GPT-4o, Claude 3.5 Sonnet, Gemini 1.5 Pro). Sinha and Pavone also wrote [[Closing the Loop on Runtime Monitors with Fallback-Safe MPC]].

## Facts

- Architecture: a fast statistical temporal action consistency detector (STAC) runs alongside a slow VLM video-QA progress monitor, and "Execution stops if either detector raises a warning" (Fig. 3 caption). The VLM path is slow: "GPT-4o’s mean response time was 14.0s" (§4.2). ^f1
- Calibration: thresholds are set to the "95-th quantile of scores" of successful in-distribution rollouts, 50 per simulated task and "M = 10 in-distribution rollouts for the real-world task" (§5). ^f2
- Hardware test: on Push Chair, "across 10 successful and 10 failed policy rollouts", "STAC detects 80% of policy failures and raises only one false alarm". The VLM alone scores 90% TPR and 100% TNR, and "Sentinel achieves a 95% detection accuracy" (§6, Table 2). ^f3
- Task-progress failures in simulation: STAC "achieves a low TPR (44%) when the policy fails in a temporally consistent manner". Adding the VLM "achieves a 93% TPR whilst incurring only a 7% increase in FPR" (§6, Fig. 6). By domain: Cover Object, "Sentinel detects 88% of failures whilst raising 11% false alarms" (Table 6, with Claude 3.5 Sonnet and prompt ensembling); Close Box, "Sentinel detects 96% of failures whilst raising 14% false alarms" (Table 7, with GPT-4o). ^f4
- Scope of the guarantee: "Proposition 2 only certifies that the FPR of STAC is low. We make no claims on combined performance of STAC and the VLM" (Appendix D). The calibration "does not guarantee the detection of failures, nor does it guarantee that we do not issue false alarms on OOD successes". The guarantee is marginal, and "STAC does not exactly satisfy Eq. 5 in our results" (Appendix D, remarks 1–3). ^f5
- Stated scope: "our approach does not provide formal guarantees on detecting failures", and "our approach is not targeted at predicting failures before they occur, but instead focuses on detecting failures as they occur" (§7, Limitations). Combining detectors may "in the worst case, increase the risk of false alarms" (§7). ^f6
- Headline: "Sentinel detects 18% more failures than using either of the two detectors alone" (Abstract). ^f7

## Views

- **Agia et al.: use different detectors for different kinds of failure.** "Our results highlight the importance of targeting complementary failure categories with specialized detectors" (§7). Erratic failures need fast detection; slow "task progression" failures can wait for a VLM. ^v1
- **The authors: VLM latency is tolerable for slow failures.** "VLM inference latency is a lesser concern for detecting task progression failures because they are likely to occur at longer timescales and do not require urgent intervention" (§4.2). This is an assumption about failure dynamics, argued rather than tested. ^v2
- **The authors: novelty detectors over-alarm.** Embedding-similarity methods "conflate OOD states with policy failure, resulting in false positives when the policy succeeds OOD" (§6). ^v3
- **The authors: better VLMs will help.** "We expect the performance of our VLM runtime monitor (and thus Sentinel) to improve with the future release of more capable VLMs" (Appendix C.2). ^v4

## Summary

Sentinel monitors diffusion-policy robots for two kinds of failure. Erratic failures, where the policy's sampled action plans jump between modes, are caught by STAC. STAC measures the statistical distance between overlapping parts of consecutive action-chunk distributions, sums it over time and alarms above a conformally calibrated threshold. Task-progress failures, where the robot acts smoothly but gets nowhere, are caught by asking a VLM about a video of the rollout so far. Either alarm stops execution.

In simulated mobile-manipulation tasks and one real chair-pushing task, the combination catches more failures than either part (93% vs 44% TPR on progress failures in simulation; on the real task, all 10 failures detected with one false alarm among 10 successes). Embedding-novelty baselines mistake successful out-of-distribution runs for failures.

The evidence is limited. The hardware test has 20 rollouts, and the VLM and prompt were chosen per domain. The formal guarantee covers only STAC's false-alarm rate on in-distribution successes, not the VLM, not failures caught and not shifted conditions. The authors are explicit that Sentinel detects failures as they happen rather than predicting them. Later detectors ([[Can We Detect Failures Without Failure Data - Uncertainty-Aware Runtime Failure Detection for Imitation Learning Policies]], [[Failure Prediction at Runtime for Generative Robot Policies]]) use STAC as a baseline and criticise its latency and its cumulative scoring.

## Key numbers

- Real Push Chair test: 10 successes + 10 failures; Sentinel TPR 1.00, TNR 0.90, 95% accuracy (§6, Table 2; ^f3).
- Calibration: M = 50 (simulation), M = 10 (real) at the 95th quantile (§5; ^f2).
- Progress failures: STAC 44% TPR; Sentinel 93% TPR with +7% FPR (§6; ^f4). Per domain: 88%/11% (Cover Object), 96%/14% (Close Box) (Tables 6–7; ^f4).
- GPT-4o mean response 14.0 s (§4.2; ^f1).

## Methods and limits

- Importer's check, not the authors': Appendix D's Theorem 1 sets the threshold at the ⌈(M+1)(1−δ)⌉/M empirical quantile. With M = 10 and δ = 0.05, that rank is ⌈10.45⌉ = 11, which exceeds 10, so the valid threshold is infinite. The finite 95th-quantile threshold used on hardware (^f2) therefore does not carry Proposition 2's finite-sample guarantee. With M = 50 the rank (49) is valid.
- Detection, not prevention (^f6). No fallback, hand-off or stopping-safety behaviour is evaluated.
- Small, balanced real-world test (^f3). The VLM choice and prompt ensembling vary by domain (^f4), so system-level numbers are not one fixed configuration.
- Developer-run; no independent replication.
