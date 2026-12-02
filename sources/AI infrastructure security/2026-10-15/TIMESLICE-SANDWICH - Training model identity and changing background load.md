---
type: "source"
kind: "paper"
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
title: "TIMESLICE-SANDWICH: A GPU Side-Channel Attack Exploiting Time-Sliced Scheduling"
author: ["Kim, Hodong","Lim, Gyeongsup","Shin, Seunghee","Shin, Youngjoo","Hur, Junbeom"]
issued: "2026-08"
publisher: "35th USENIX Security Symposium"
link: "https://www.usenix.org/conference/usenixsecurity26/presentation/kim-hodong"
tier: 2
bib: "page"
retracted: false
---

# TIMESLICE-SANDWICH: A GPU Side-Channel Attack Exploiting Time-Sliced Scheduling

## Provenance
Read final proceedings §§5–7 and ethical/open-science statements, pp.5295–5314. Found through the Behind Bars USENIX session. [Final PDF](https://www.usenix.org/system/files/usenixsecurity26-kim-hodong.pdf); artifact DOI 10.5281/zenodo.17987226 identifies code, not this paper. No paper DOI/arXiv ID found.

## Who is behind it
Korea University and SUNY Binghamton researchers evaluate their own attack. Funding includes Korea's IITP and NRF/MSIT grants (acknowledgments, pp.5308–5309). The published artifact excludes trained classifiers and some sensitive components; no independent reproduction was performed here.

## Facts

- A native CUDA spy classifies the training workload among "20 candidates" (§5.2, p.5304), using shared-GPU scheduling timings rather than performance counters. As of August 2026; original controlled experiment on RTX2080Ti/3080/4090. ^f1
- Average F1 is "94.40%" across the three GPUs and identical/disjoint input conditions (Table 3, p.5305). Original known-candidate result, same edition; disjoint images are not unknown model architectures. ^f2
- Background-workload mismatch matters: Table 5 reports mean F1 85.87% with matching noise versus 67.67% with different noise, worst 50.16%. Anchor: "noise level differs" (Table 5, p.5306). Original RTX4090 Gaussian-background experiment, same edition. ^f3
- Model profiling describes "20,000 samples" and also 100 samples/model across 20 models (§5.2, p.5304). These counts disagree; this reading does not reconcile them. Original reporting discrepancy, same edition. ^f4
- The authors explicitly conducted experiments "without involving real-world cloud deployments or external users" (ethical considerations, p.5309). Original scope statement, same edition. ^f5

## Views

- Kim and colleagues propose timing restrictions, scheduling controls and isolation (§7); NVIDIA's response recommends MIG/confidential computing for sensitive deployments. These are mitigation recommendations, not measured CC-On attack results. ^v1

## Summary
Time slices provide a signature even when an observer cannot read counters or compete for a specific cache line. The learned signature identifies which of 20 reference vision models is being trained. It establishes training-model identity under a defined workload mix; it does not establish a binary training-versus-inference classifier.

Changing background activity substantially weakens classification. This is direct evidence that a clean-reference signature can fail under operational shifts, although the Gaussian background is not an optimized tenant evasion strategy. The separate website-fingerprinting experiment is not evidence about arbitrary AI-task semantics.

## Key numbers

- 94.40% model-classification F1, 20 candidates (f1–f2).
- Matching/mismatched background F1: 85.87%/67.67%; worst 50.16% (f3).

## Methods and limits

LSTM classifier on single-epoch traces; native co-resident CUDA process required. Classifier sequence padding is preprocessing, not evaluated workload camouflage. Unknown architectures, workload batch-size changes, deliberate disguise, real cloud deployment and CC-On were not tested. The model sample-count discrepancy limits precise dataset accounting.
