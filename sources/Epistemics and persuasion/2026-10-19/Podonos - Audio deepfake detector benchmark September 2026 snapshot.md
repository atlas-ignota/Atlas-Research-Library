---
type: source
kind: dataset
title: "Deepfake Audio Detection Benchmark"
author: ["Podonos"]
publisher: "Podonos / GitHub"
link: "https://github.com/podonos/audio-dfd-benchmark"
accessed: 2026-10-19
license: "MIT for benchmark code; source audio retains separate licenses/terms"
tier: 2
bib: page
retracted: false
areas: ["Epistemics and persuasion"]
topics: ["Machine deepfake detector evaluation and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
status: unreviewed
standing: noncanonical
---

# Podonos audio detector benchmark

## Provenance

README/DATASET.md read; [snapshot](https://github.com/podonos/audio-dfd-benchmark/blob/52f10e220ae747c6478085a67647204dcc409dfc/README.md) commit September 21, 2026; accessed October 19. Release date unestablished.

## Who is behind it

Podonos scores the benchmark; funding/conflict disclosures unestablished. Execution provenance varies.

## Facts

Snapshot as of 2026-09-21; individual evaluation dates vary.

- Dataset: “4,524 audio files”, 2,262 real/2,262 generated, six formats, approximately 25 generators (DATASET.md). Curated English speech/clones, not collected incidents. ^f1
- Leaderboard: deetech accuracy 99.56%, FPR/FNR 0.4%/0.4%; Hive 83.53%, 2.4%/30.5%; Reality Defender 71.27%, 53.7%/3.6%, on 3,745 accepted files, rejecting 17.2% (named rows). Original results; columns checked. ^f2
- “we did not run the system” describes non-‡ submissions: evaluator-scored vendor predictions. Hive, Reality Defender and older Resemble rows carry ‡: evaluator-executed API tests (verification note). ^f3

## Views

- Podonos warns accepted-subset rows are not directly comparable with full-coverage rows (legend). ^v1

## Summary

Named-product scores use private evaluator labels, mostly trusting vendor predictions. Derived telephony tracks are announced; this leaderboard covers studio audio.

## Key numbers

- FPR means real flagged fake; FNR means fake missed. Denominator/coverage differs for rejecting systems.

## Methods and limits

Hidden labels limit reproduction. Runners/thresholds affect results; latency mixes environments. No deployment prevalence or probability calibration.
