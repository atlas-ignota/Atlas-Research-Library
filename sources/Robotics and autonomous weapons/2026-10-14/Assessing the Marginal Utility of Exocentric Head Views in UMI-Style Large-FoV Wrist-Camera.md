---
type: source
kind: paper
title: "Assessing the Marginal Utility of Exocentric Head Views in UMI-Style Large-FoV Wrist-Camera Manipulation"
author: ["Duan, Yuhui","Jin, Shi","Wang, Yuntian","Wang, Jin","Liu, Siao","Gao, Wenchang","Zhaxizhuoma","Ding, Yan"]
issued: "2026-10-08"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.14075"
arxiv: "2610.14075"
license: "CC BY 4.0"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot policy evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Assessing the Marginal Utility of Exocentric Head Views in UMI-Style Large-FoV Wrist-Camera Manipulation

**Provenance.** Public technical-report preprint checked in exact arXiv v1 HTML. Reading scope: Read abstract, evaluation schedule, main table excerpts, FoV result commentary and limitations; code/figures/videos uninspected.

**Who is behind it.** Soochow University, Shanghai Jiao Tong, Fudan, Xi’an Jiaotong-Liverpool and an independent researcher. Authors design/evaluate camera configurations themselves; no independent replication inspected.

## Facts

- Evaluation uses a "Fixed 4/3/3 initial-layout schedule" with 800 demonstrations/task in the main comparison (Table 2). (Table 2; as of 2026-10-08; original source). ^f1
- Task A raw head input raises completion 50→90% but lowers quality success 40→0%; FinalScore includes a "high-quality bonus" (Table 4). (Table 4; as of 2026-10-08; original source). ^f2

## Views

- Duan and colleagues argue camera utility depends on task-relevant information and successful integration, rather than camera count. ^v1

## Summary

The camera study compares alternative observations in a fixed manipulation setting. Completion and quality can rank the same design differently, illustrating why success definitions should be preserved when evaluating added sensors. The schedule and demonstration allocation also constrain generalization. An apparent improvement on one outcome does not establish that more camera information produces a better overall policy, or that the same result transfers to different hardware and tasks.

Duan and colleagues argue camera utility depends on task-relevant information and successful integration, rather than camera count.

Library assessment based on the imported draft and sampled checks: Fixed layouts and unpaired training-seed comparisons limit inference. Quality thresholds heavily influence rankings; completion and quality differ. Cropping simulates narrower views, not actual D435 hardware. Demonstration scaling holds optimization steps fixed, not epochs; three data sizes do not establish a scaling law. Masking sensitivity is neither attention nor success evidence. Unscored toy-transfer examples cannot establish causal reliance on head imagery.

Three tabletop tasks, six view configurations, small fixed-layout robot rollouts. Narrow FoV is simulated by cropping rather than physical camera replacement. Data-size comparison keeps 60,000 optimization steps, changing epochs; action masking measures sensitivity rather than attention or causal success.

Read abstract, evaluation schedule, main table excerpts, FoV result commentary and limitations; code/figures/videos uninspected.

## Key numbers

- See Facts for the checked parameters and outcome definitions; no additional numerical claim is retained here.

## Methods and limits

Three tabletop tasks, six view configurations, small fixed-layout robot rollouts. Narrow FoV is simulated by cropping rather than physical camera replacement. Data-size comparison keeps 60,000 optimization steps, changing epochs; action masking measures sensitivity rather than attention or causal success.

## Source check

Two quoted draft facts were checked against the primary text. Do not identify cropping with actual D435 performance. Intermediate-FoV bootstrap intervals overlap zero; rankings are descriptive with fixed small rollout sets.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.14075v1)
