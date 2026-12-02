---
type: source
kind: paper
title: "OVIG: Optimistic Verification of AI Training Integrity via Gradient Signals"
author: ["Su, Hongxu", "Yao, Jianzhu", "Zhang, Huan", "Wang, Xuechao", "Viswanath, Pramod"]
issued: 2026-06-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.21045"
doi: "10.48550/arXiv.2606.21045"
arxiv: "2606.21045"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
---

# OVIG: Optimistic Verification of AI Training Integrity via Gradient Signals

**Provenance.** Forward-citation search; read v2 (2026-09-29), threat model, cost table and limits with a parallel reader.

**Who is behind it.** HKUST Guangzhou, Princeton and UIUC researchers evaluating their own proposed protocol. The bibliography helper verified the arXiv record and returned `retracted: false` on 2026-10-13.

## Facts
- Cost accounting updates a "24.9M-parameter MLP projection" in Qwen3-4B (§V-G), modeling one million SGD steps. Five auditors, 5% auditing and stride 2,000 give 1.143× compute (Table IX). As of v2; original calculation. ^f1
- Assumptions include "Honest committee majority" and "Rational participants" (§III-C). As of v2; original protocol scope. ^f2

- The evaluated attack class is "gradient-visible deviations" (§III-A, p.3). In §V-C, p.9, all 1,000 intervals are audited, with 200 attacked. As of September 2026 v2; original design, distinct from the 5% cost scenario. ^f3

## Views
- The authors propose sampled replay with empirical gradient bounds and financial settlement for outsourced-training integrity, while explicitly denying universal execution assurance (§VI). ^v1

## Summary

OVIG proposes interval commitments and sampled replay to make outsourced-training checks cheaper. A trainer retains endpoint states and committed information that allow selected intervals to be opened and replayed. Honest executions across hardware calibrate bounds on gradient differences. A committee evaluates disputes and an economic settlement mechanism is intended to deter deviation. The desired endpoint is confidence that specified deviations will be exposed or rendered unprofitable, rather than a universal execution or behavioral proof.

The detection results and cost model use different audit regimes. The attack study audits all 1,000 intervals, of which 200 contain an attack. Zero observed success in opened intervals does not establish zero undetected deviation with a 5% audit fraction. The cost calculation uses SGD updates to a 24.9M-parameter projection within Qwen3-4B, models one million steps, and gives 1.143× total compute for five committee members, stride 2,000 and 5% auditing. Calibration and task publication are excluded. These denominators should travel with comparisons to frontier-training overhead.

Honest committee majority excludes coordinated majority corruption. Rational-participant deterrence depends on private deviation benefits and penalties, which need not constrain a determined state. Optimizer state is retained for replay, but direct attacks on that state remain outside the evaluated class. Empirical gradient bounds can become inappropriate after configuration changes, and disputes do not provide data privacy. This is a concrete efficiency proposal with a deliberately bounded assurance claim.

## Key numbers
- Five auditors, 5% audit fraction, stride 2,000: 1.143× compute (Table IX; f1); calibration/publication excluded.

- Detection study audits all 1,000 intervals, including 200 attacked intervals (§V-C, p.9; f3).

## Methods and limits
Tested attacks are rejected in opened intervals. Majority corruption is excluded; bounds may fail after configuration changes. V2 includes optimizer replay state; direct attacks on that state remain excluded.
