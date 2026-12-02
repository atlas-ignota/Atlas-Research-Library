---
type: "source"
kind: "paper"
title: "GPU Fingerprinting for Location Verification"
author: ["Tee, Wayne","Happel, Jonathan"]
issued: "2026-05-03"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.01930"
arxiv: "2605.01930"
accessed: "2026-10-14"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI chip diversion and export verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# GPU Fingerprinting for Location Verification

**Provenance.** Original Pivotal/TamperSec study, found through current location-verification searches. Read v1 HTML and the v2 PDF dated June 1, 2026, including evaluation, limitations and acknowledgements. v2 is the ICML 2026 Technical AI Governance Research workshop edition of the same work. [Code and data](https://github.com/waynetee/gpu-fingerprinting) are linked; not executed here.

**Who is behind it.** Tee is at Pivotal Research and Happel at TamperSec. Work was supported through the Pivotal Research Fellowship; specific funders are not named. The authors favor chip governance and test their own fingerprint function. v2 discloses human-reviewed LLM assistance with ideas, code and editing.

## Facts

- The evaluation uses 24 H200 GPUs on vast.ai, two seeds and ten runs per combination, totaling 480 runs. "Each run takes about 2.9 seconds" (v2 §4, p.3). May–June 2026; original measurements. ^f1
- Table 1 reports single-run identification of 98.8% (95% CI 97.3–99.5%) and paired-run identification of 100.0% (98.5–100%). The endpoint is "re-identification accuracy" (v2 §4.2, p.3), not geographic position error. June 2026; original held-out-run evaluation. ^f2
- The authors say "further research is needed to establish the security of the algorithm" (§6, p.4). June 2026; original scope statement. Stability over transport, lifecycle and temperature, optimization and simulation attacks remain future work (§5). ^f3

## Views

- Tee and Happel propose registering challenge-dependent physical fingerprints to reduce dependence on extractable on-chip identity keys. They regard repeated red-teaming and deeper proprietary GPU knowledge as necessary before confident deployment (§§2,5). ^v1

## Summary

Location verification needs both a distance bound and assurance about which chip answered. If a key can be extracted, a nearby proxy may answer for a remotely moved accelerator. This study explores a substitute identity signal: manufacturing variation in the order that GPU threads win races to increment a counter.

The implemented fingerprint depends on a seed. A verifier would enroll fingerprints before sale and later issue fresh, unpredictable challenges, preventing simple reuse of a previously observed response. In the experiment, nearest-neighbor distance among stored traces usually identifies the correct H200, and considering two verification runs improves accuracy within this small cohort. An additional eight-GPU, sixteen-seed experiment checks whether different seeds produce distinct traces.

The measurement is promising for device identity, but the full security argument is untested. An adversary might optimize the computation, overclock it or model the fingerprint, gaining time to relay a distant response. The roughly three-second measurement runtime also needs predictable timing if it is to support a tight geographic bound. The authors explain this issue without demonstrating a secure distance-bounding protocol.

The paper does not report location-error distributions, a hostile relay test, lifecycle stability or a large-scale enrollment deployment. Its 100% result applies to paired re-identification within the measured sample, not universally correct chip tracking.

## Key numbers

- 24 H200s; 480 runs; roughly 2.9 seconds/run (§4; f1).
- 98.8% single-run, 100% paired-run identification, with confidence intervals in f2 (Table 1).
- Eight GPUs and sixteen seeds for a separate cross-seed distance check (§4.3).

## Methods and limits

Empirically tuned atomic-operation races, nearest L1-distance matching and splits of eight enrollment/two verification runs. Small same-generation cohort; no measured adversarial spoofing, geographic accuracy or thermal/lifecycle robustness. The requirements are stronger than the demonstrated recognition task.
