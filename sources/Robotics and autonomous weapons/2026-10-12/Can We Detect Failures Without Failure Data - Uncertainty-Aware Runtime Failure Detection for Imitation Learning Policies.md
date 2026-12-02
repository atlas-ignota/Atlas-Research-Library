---
type: source
kind: paper
title: "Can We Detect Failures Without Failure Data? Uncertainty-Aware Runtime Failure Detection for Imitation Learning Policies"
author: ["Xu, Chen", "Nguyen, Tony Khuong", "Dixon, Emma", "Rodriguez, Christopher", "Miller, Patrick", "Lee, Robert", "Shah, Paarth", "Ambrus, Rares", "Nishimura, Haruki", "Itkina, Masha"]
issued: 2025-03-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2503.08558"
arxiv: "2503.08558"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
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

# Can We Detect Failures Without Failure Data? (FAIL-Detect)

**Provenance.** An arXiv preprint (v1 11 March 2025 per `bib`; the v3 PDF read here is dated 20 June 2025). The arXiv comments say "Accepted by Robotics: Science and Systems 2025"; the RSS XXI version is DOI 10.15607/RSS.2025.XXI.073 (`bib` verified, issued 2025-06-21; not read separately). The method is called FAIL-Detect. The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib`, read the whole v3 PDF (main text, Appendices A–D, Tables I–III) with `fetch-source`, and checked every quote. It also read two files of the released code at commit b758e55f7c0c988188f2e4876ffc03ae8a3c30ed (`UQ_test/plot_with_CP_band.py` and `UQ_test/timeseries_cp/methods/functional_predictor.py`, via raw.githubusercontent.com). The code was read, not run.

**Who is behind it.** Nine authors are at Toyota Research Institute (TRI); Robert Lee is at Woven by Toyota. The acknowledgement says "This work was primarily done during an internship at Toyota Research Institute (TRI)". There is no separate funding or competing-interest statement. A carmaker's research lab is evaluating its own method. The main baseline (STAC, from [[Unpacking Failure Modes of Generative Policies - Runtime Monitoring of Consistency and Progress]]) was reimplemented without its VLM component.

## Facts

- Method: scores are trained "on action and/or observation pairs from successful trajectories only", and a time-varying conformal band is then calibrated on successful rollouts (§IV). The guarantee claimed is that the rule "controls the false positive rate (successes marked as failures) at level α" (§IV-B). It bounds false alarms on in-distribution successes, not missed failures. ^f1
- Headline accuracy: "the average best balanced accuracy across FAIL-Detect’s score candidates is ∼ 78% in simulation (Fig. 4) and ∼ 72% on the robot hardware tasks (Fig. 5)" (§VI-A). That is the best candidate per setting, averaged; it is not one fixed detector. ^f2
- Sample sizes: there are far fewer hardware rollouts "(i.e., 50 rollouts) compared to the simulation tasks (i.e., 2000 rollouts)" (§V). Hardware test sets have 20 rollouts with setting-dependent bands and 50 with ID-only bands. The FoldRedTowel OOD band is calibrated on 4 successes for the mean and 13 for the width (Table III). Where a test set had five or fewer failures, the authors "include all the failure ones in the test set" (Table II caption). ^f3
- Calibration needs target-environment successes on hardware: with ID-only bands, most methods degrade, "at times yielding low or close to zero TNR due to most rollouts being marked as failure" (§VI-C). ^f4
- Baseline handling: "We did not employ the VLM component of the STAC failure detector", and because of STAC's latency "we omit its comparison on the two robot hardware tasks" (§V). ^f5
- Metric definition: the authors write "we denote failed rollouts as one" and define weighted accuracy as β·TPR + (1 − β)·TNR, with β the share of successful rollouts (§V). Failure recall is therefore weighted by the success share, the reverse of ordinary prevalence weighting. The released code matches: `tnr_weight = y_true.sum() / len(y_true)` and `tpr_weight = 1 - tnr_weight`, where `y_true` is the failure indicator (`plot_with_CP_band.py`, lines 169–170). ^f6
- Band width: Appendix B says "The band width h is finally computed as the (1 − α)-quantile of S". The released code uses `band_width = np.quantile(calibration_scores, 1 - alpha)`, with the finite-sample rank correction `np.ceil((calibration_size + 1) * (1 - alpha))` commented out (`functional_predictor.py`, lines 131–135). Appendix B writes the residual as µt minus the score, while the code's upper bound uses the score minus µt. ^f7
- Significance level: the paper says "We pick α = 0.05 (or 95% confidence interval) throughout experiments" (Appendix B). The released plotting script's `get_alpha()` returns 0.05, 0.0125, 0.01 or 0.025 depending on policy type and task (`plot_with_CP_band.py`, lines 330–341). A branch for Can with fewer than 20 training rollouts returns random placeholders (`np.random.rand(10)`, line 218). The default `--num_train` of 300 (line 391) does not trigger it. The importer did not establish which settings produced the published figures. ^f8
- Speed: "logpZO score computation takes 0.04 s (Square) and 0.033 s (Transport) per time step, while STAC requires 1.45 s for both tasks" on an A6000 GPU (§VI-B). ^f9

## Views

- **Xu et al. (TRI): failures can be caught without failure data.** "Crucially, we demonstrate that unseen failures can be effectively detected without access to failure data" (§VIII). Their evidence is four simulated Robomimic tasks and two bimanual hardware tasks. ^v1
- **The authors: false alarms remain a problem off-distribution.** They write that "we acknowledge the existence of false positives, especially in OOD settings where the trajectories degrade in performance" (§VII). They argue that slow or jittery but successful OOD runs score high, "suggesting they should potentially be classified as failures" (§VI-C). ^v2
- **The authors: STAC is too slow to be useful.** In simulation, STAC is the slowest method, "detecting failures only after the average success trajectory time, rendering the detection not practical" (Fig. 4 caption). Sentinel's own authors use a VLM for slow failures; see [[Unpacking Failure Modes of Generative Policies - Runtime Monitoring of Consistency and Progress]]. ^v3

## Summary

FAIL-Detect treats robot failure detection as sequential out-of-distribution detection. A small network is trained only on successful demonstrations to produce a scalar "how unusual is this" score from observations and/or planned actions. The best score, logpZO, is a flow-matching density proxy. A time-varying threshold is then set by functional conformal prediction from a set of successful rollouts. The pitch is practical: failures are too varied to collect, but successes are plentiful.

In four simulated tasks and two bimanual towel and spill tasks on Franka arms, learned scores beat post-hoc ones. The best candidate per setting averages about 78% balanced accuracy in simulation and 72% on hardware, usually raising alarms before an average successful run would finish. The hardware evidence is thin, though: test sets of 20–50 rollouts, calibration from as few as 13 successes, some test sets stacked with every available failure, and near-zero true-negative rates when the band is not recalibrated in the new environment. That last point means a deployer needs successful runs in each new setting before the detector is usable.

The conformal guarantee is narrower than the abstract's "statistical guarantees" suggests. It bounds false alarms on new successful runs drawn like the calibration set. It says nothing about catching failures or about successful runs in shifted conditions. The released code also differs from the paper in places that affect that guarantee (see Methods and limits). Successors [[SAFE - Multitask Failure Detection for Vision-Language-Action Models]] and [[Failure Prediction at Runtime for Generative Robot Policies]] build on and compare against it.

## Key numbers

- ∼78% (simulation) and ∼72% (hardware) average best balanced accuracy (§VI-A; ^f2).
- 2,000 simulated vs 50 hardware rollouts; hardware test sets of 20 or 50; calibration as small as 4 + 13 successes (§V, Table III; ^f3).
- α = 0.05 stated; released script uses 0.01–0.05 (Appendix B; code; ^f8).
- 0.04 s vs 1.45 s per step for logpZO vs STAC (§VI-B; ^f9).

## Methods and limits

- Importer's check, not the authors': with 13 calibration trajectories, the split-conformal rank for 95% is ⌈14 × 0.95⌉ = 14, which exceeds 13. A finite-sample 95% guarantee then needs an infinite threshold. The uncorrected `np.quantile` gives a finite one, which a new exchangeable success exceeds with probability of at least 1/14 (about 7%). This bounds the guarantee, not the observed false-alarm rate. The authors note that on hardware "the effect is muted due to the limited number of rollouts and therefore constant calibration quantiles for small α" (Appendix D).
- Detection only. No stopping, fallback or recovery behaviour is tested. Detection time is measured against average task duration, not against when harm becomes irreversible. On why a fallback must itself be made safe, see [[Closing the Loop on Runtime Monitors with Fallback-Safe MPC]].
- Out-of-distribution is not the same as failure. Successful but unusual runs get flagged (^f4, ^v2).
- Developer-run evaluation, single-task policies, no independent replication. The weighted-accuracy metric (^f6) should not be read as ordinary accuracy.
