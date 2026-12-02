---
type: "source"
kind: "paper"
title: "SafeLoop: Risk-Aware Rollback for Vision-Language-Action Manipulation"
author: ["Lou, Zeyu","Zhang, Tianran","Yue, Xinquan","Jing, Ya","Si, Chenyang"]
issued: "2026-09-22"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.26313"
arxiv: "2609.26313"
accessed: "2026-10-13"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies","Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SafeLoop: Risk-Aware Rollback for Vision-Language-Action Manipulation

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. Editions/copies: [arXiv edition](https://arxiv.org/html/2609.26313).

**Who is behind it.** Framework developers; affiliations and funding not audited.

## Facts

- 24 tasks and 16 seeds yield 384 rollouts per method; OpenVLA-OFT body hazard incidence changes 22.9 to 5.7%, success 67.7 to 68.2%. Exact excerpt: "macro-averages over tasks" ([Section IV-A/B](https://arxiv.org/html/2609.26313)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- A saved waypoint is below a configured risk threshold; valid collision-checked return paths are required, with simulation state-restoration fallback. Exact excerpt: "not a formal certificate" ([SectionIII-C,Recoveryandtraining](https://arxiv.org/html/2609.26313)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Authors: rollback can reduce hazards while retaining task success. No quantitative confidence level was stated in the passages examined. ^v1
- Checker: safe waypoints and robot restoration need independent validation. This is an importer inference. ^v2

## Summary

SafeLoop wraps a frozen vision-language-action policy with a risk predictor, checkpoint memory and a learned decision process choosing continuation, recording or rollback. The predictor supplies hazard probabilities and time-to-hazard signals, while rollback targets a stored robot configuration. Simulation evaluates twenty-four tasks with sixteen seeds each and reports task macro-averages. For OpenVLA-OFT, body-hazard incidence falls from 22.9 to 5.7 percent while success changes from 67.7 to 68.2 percent. The source expressly says a waypoint below the risk threshold is not a formal safety certificate. Rollback requires a valid target and collision-checked path, with simulation state restoration available as fallback.

The mechanism can interrupt a developing hazard and let a stochastic base policy attempt another continuation, while leaving its underlying task competence largely unchanged. Its inferential target is the named hazard and completion metrics under the specified wrapper and recovery protocol. Restoring robot configuration does not undo irreversible object changes, which remain hazards or failures in the evaluation. The separate metrics also permit one method to reduce object hazards while another performs better on body hazards. The checked passages support bounded recovery benefits rather than universal reversibility or certification.

## Key numbers

- 24 tasks and 16 seeds yield 384 rollouts per method; OpenVLA-OFT body hazard incidence changes 22.9 to 5.7%, success 67.7 to 68.2%. (Section IV-A/B; see Facts.)

## Methods and limits

Frozen-policy wrapper, learned risk forecasts and constrained waypoint rollback.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read primary cited passages and immediate relevant methods/results context; no whole-paper verification or replication. A subsequent helper retry verified the bibliography and retraction status. Its first-publication date is kept separate from the edition read in the cited passages.
