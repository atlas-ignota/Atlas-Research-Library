---
type: source
kind: post
title: "Open Sourcing Monitorability Evaluations"
author: ["Guan, Melody Y.", "Wang, Miles", "Carroll, Micah", "Dou, Zehao", "Wei, Annie Y.", "Williams, Marcus", "Arnav, Benjamin", "Huizinga, Joost", "Kivlichan, Ian", "Glaese, Mia", "Pachocki, Jakub", "Baker, Bowen"]
issued: 2026-04-23
publisher: "OpenAI Alignment Research Blog"
link: "https://alignment.openai.com/monitorability-evals/"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI monitor calibration and adversarial evaluation","Agent trace integrity and monitorability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Open Sourcing Monitorability Evaluations

**Provenance.** Read complete primary update linked to [[Monitoring Monitorability]]; a methodological correction/release, not independent replication. [Code](https://github.com/openai/monitorability-evals) identified, not executed.

**Who is behind it.** Original OpenAI authors, correcting and releasing part of their own evaluation suite.

## Facts

- New filtering "separates eligibility from estimation within each instance" (Filtering section). April 2026 original correction. ^f1
- Uses 30 samples/arm, a 60% eligibility split and Wald cutoff 1.96 (Cross-fit eligibility). April 2026 original procedure; remaining samples estimate the metric. ^f2
- At RL steps ≥600, valid sandbagging instances fall "below the 10% reporting threshold" (Real-world application). April 2026 reanalysis invalidates an apparent earlier monitorability drop. ^f3
- Released scaffold uses "mocked model and monitor outputs" (release description); private sabotage and several Flaky-Tools datasets are omitted. April 2026 original release scope. ^f4

## Views

- OpenAI recommends continued monitorability reporting and argues cross-fitting reduces noise-driven selection bias (opening/Filtering section); no general evasion guarantee. ^v1

## Summary

Selecting and estimating effects from the same noisy observations can manufacture an apparent monitorability trend. The release changes instance eligibility and exposes only part of the original suite.

**Library interpretation.** A falling monitoring score is an observation that needs diagnosis. Possible explanations include a changed observation channel, weaker monitoring, changed target behavior, a changed task mix, or unstable labels. The interpretation that an agent learned to hide is only one candidate. When the target behavior becomes rare, a conditional detection score may no longer be reliably estimated even if the model still produces many ordinary outputs.

The correction therefore matters to comparisons across training checkpoints and system cards. It should also distinguish an unavailable estimate from a measured zero: those statements imply different responses.

For reproducibility, a dataset release is useful evidence of access, while an illustrative scaffold is a starting point for implementation. Independent evaluators still need to validate actual sampling, grading and aggregation against known cases.

## Key numbers

- Sampling/split/cutoff: ^f2; reporting boundary: ^f3.

## Methods and limits

Within-instance sample splitting; synthetic illustrations plus sandbagging reanalysis. No authoritative-log attack or general deployed-monitor validation is tested.
