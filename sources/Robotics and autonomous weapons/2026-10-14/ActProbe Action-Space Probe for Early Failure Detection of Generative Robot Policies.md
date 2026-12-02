---
type: source
kind: paper
title: "ActProbe: Action-Space Probe for Early Failure Detection of Generative Robot Policies"
author: ["Huang, Bingjia","Li, Xiangyu","Wang, Xiang","Mi, Liang","Hao, Zixu","Wang, Weijun","Wu, Hao","Li, Kun","Liu, Yunxin","Cao, Ting"]
issued: 2026-06-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.08508"
arxiv: "2606.08508"
accessed: 2026-10-14
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# ActProbe: Action-Space Probe for Early Failure Detection of Generative Robot Policies

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 3 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main text and calibration, hardware and reinforcement-learning appendices. Code not run.

## Who is behind it

Tsinghua AIR researchers and collaborators; developer-led preprint; no funding claim independently checked.

Draft’s assessment: Preprint with simulations and limited hardware data. Stronger evidence for detector ranking than deployment readiness; headline real-world language obscures offline evaluation.

## Facts

- Hardware detectors run “offline” on recorded trials. Appendix F. Table 5 reports only 6/12 and 5/12 detector-correct outcomes across two picking tasks. Correct means silence on success or an alert on failure. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- False-positive control holds “Under exchangeability”. Appendix A. Threshold calibration uses simulation successes; this does not automatically guarantee the same bound under distribution shift. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- The “2.9” interaction-efficiency factor compares detector-assisted auto-reset against a default schedule with idle periods. Appendix G; it is not the isolated benefit over auto-reset alone. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Authors favour action-consistency and magnitude signals over hidden-state access or repeated sampling. Moderate weight for benchmark efficiency and transfer within tested tasks. ^v1

Analyst: the hardware study does not test whether acting on an alarm prevents injury or achieves safe recovery. Task failure is not necessarily a safety violation, and a consistent unsafe action could evade this kind of signal. ^v2

## Summary

ActProbe estimates impending task failure from emitted robot actions. It combines disagreement between successive action chunks with command magnitude, feeding a small recurrent network conditioned on the task. Simulation comparisons address detection accuracy, alert timing and transfer to unseen tasks. The physical experiment uses recorded manipulation runs from a Unitree G1-D; detectors are replayed afterward, rather than controlling recovery during the trial. Calibration uses successful simulator rollouts, so its false-positive guarantee requires exchangeability with deployment data. The reinforcement-learning application terminates predicted failures and begins new episodes. Its efficiency ratio includes removal of idle intervals by automatic resetting. Appendix G additionally retrains the detector during reinforcement learning, despite main-text wording suggesting no added training. These results support a lightweight monitoring approach but leave safe intervention and recovery untested.

## Key numbers

- Table 5: 6/12 pear, 5/12 milk; Appendix F: alpha=.15.
- Appendix G: 2.9-fold versus default schedule.

## Methods and limits

- Small hardware sample; code not run.

## Source check — 2026-10-14

- f1: verified (Appendix F, Trial protocol; Table 5). Replay; detector-correct counts are 6/12 and 5/12. [Primary passage](https://arxiv.org/html/2606.08508v1).
- f2: verified (Appendix A, Threshold calibration). Exact quotation and its immediate context hold. [Primary passage](https://arxiv.org/html/2606.08508v1).
- f3: verified (Appendix G, Rollout schedules). Auto-reset plus detector compared with default RLinf. [Primary passage](https://arxiv.org/html/2606.08508v1).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/html/2606.08508v1).
- [Source edition / access route](https://arxiv.org/abs/2606.08508).
