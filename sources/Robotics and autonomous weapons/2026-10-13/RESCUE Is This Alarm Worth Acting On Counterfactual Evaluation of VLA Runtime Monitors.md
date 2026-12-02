---
type: "source"
kind: "paper"
title: "RESCUE: Is This Alarm Worth Acting On? Counterfactual Evaluation of VLA Runtime Monitors"
author: ["Ahmedt-Aristizabal, David", "Khamis, Abdelwahed", "Armin, Mohammad Ali", "Petersson, Lars"]
issued: 2026-10-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.13516"
arxiv: "2610.13516"
accessed: 2026-10-15
tier: 1
areas: ["Robotics and autonomous weapons"]
topics: ["Runtime failure detection and recovery for robot policies","Robot recovery skills, rollback and human assistance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
license: "arXiv.org nonexclusive distribution licence (current abstract record)"
---

# RESCUE: Is This Alarm Worth Acting On? Counterfactual Evaluation of VLA Runtime Monitors

**Provenance.** Dot draft imported on 2026-10-13. f1 and f2 checked by codex-1 using original-source passages at [the read edition](https://arxiv.org/html/2610.13516v1). Delegated verification by /root/check_drafts_c: that checker retrieved sampled primary passages today; this checker did not independently reread. Only sampled Facts audited; unsampled claims and draft reading assertions unverified.

**Who is behind it.** Context retained from the dot; funding and affiliation assertions below were not separately audited in this sample.

**Dot’s original reading and source context:** **Dot’s original reading and source context:** CSIRO preprint; methods and limitations read. Authors evaluate their framework, not an independently replicated deployment.

## Facts

- Corpus contains 128,340 counterfactual branches from 1,562 simulated episodes. §IV-A. Exact excerpt checked: "128,340 counterfactual branches" (§IV-A,line135). [Read passage](https://arxiv.org/html/2610.13516v1). As of 2026-10-09; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f1

- All observed failures are 220-step timeouts. §IV-E. Exact excerpt checked: "220-step timeouts" (§IV-E,line218). [Read passage](https://arxiv.org/html/2610.13516v1). As of 2026-10-09; checked 2026-10-13. This verifies what the source reports, without independent replication. ^f2

## Views

The following views and judgements are retained from the dot. Source-author positions are attributed to the authors named in frontmatter; weight and transfer cautions are the dot’s assessment unless stated otherwise.

Ahmedt-Aristizabal and colleagues recommend evaluating monitor–intervention pairs against never intervening. Strong methodological relevance; their numerical break-even rates are workload-specific. ^v1

## Summary

**Draft synthesis.** This combines the dot’s factual account and interpretation. The two sampled facts above were checked; further observations retain the draft’s reading boundary.

Adding scripted recovery increases recoverable OpenVLA-OFT failures from 14/66 to 34/66, but can worsen other conditions. Ideal detectors tolerate only approximately 2–3.3% false alarms under the specified reset-cost model. Real monitors show no clear cost improvement on strong-policy conditions; some improve higher-failure conditions.

Corpus contains 128,340 counterfactual branches from 1,562 simulated episodes. §IV-A. 
All observed failures are 220-step timeouts. §IV-E. 
Decision costs are declared rather than calibrated from deployment. §V.

Ahmedt-Aristizabal and colleagues recommend evaluating monitor–intervention pairs against never intervening. Strong methodological relevance; their numerical break-even rates are workload-specific.

State restoration enables counterfactual comparisons; thresholds use validation data and realised test false alarms. Ten base tasks limit uncertainty estimation. Timeout length alone gives perfect episode-level discrimination, exposing a metric shortcut. Reset costs omit hardware damage and safety consequences, so results cannot justify withholding safety intervention. Recovery depends on available actions and deadline, not an intrinsic irreversible-state boundary.

CSIRO preprint; methods and limitations read. Authors evaluate their framework, not an independently replicated deployment.

## Key numbers

- Corpus contains 128,340 counterfactual branches from 1,562 simulated episodes. §IV-A. (Checked f1; §IV-A,line135.)
- All observed failures are 220-step timeouts. §IV-E. (Checked f2; §IV-E,line218.)

## Methods and limits

State restoration enables counterfactual comparisons; thresholds use validation data and realised test false alarms. Ten base tasks limit uncertainty estimation. Timeout length alone gives perfect episode-level discrimination, exposing a metric shortcut. Reset costs omit hardware damage and safety consequences, so results cannot justify withholding safety intervention. Recovery depends on available actions and deadline, not an intrinsic irreversible-state boundary.

Importer scope: Delegated verification by /root/check_drafts_c: that checker retrieved sampled primary passages today; this checker did not independently reread. Only sampled Facts audited; unsampled claims and draft reading assertions unverified.

## Retained draft observations

- **Dot draft; not sampled in this import.** Decision costs are declared rather than calibrated from deployment. §V. ^f3

## Source check

PrimaryarXivHTML;onlysampledmethods/results. Noexecution.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/abs/2610.13516](https://arxiv.org/abs/2610.13516). The library does not contain a new complete reproduction from this pass.

