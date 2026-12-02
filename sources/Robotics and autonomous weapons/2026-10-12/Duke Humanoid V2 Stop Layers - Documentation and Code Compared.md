---
type: "source"
kind: "webpage"
title: "Duke Humanoid V2 — Bring-up and stop-layer implementation"
author: ["General Robotics Lab, Duke University"]
issued: 2026-09-22
publisher: "Duke University General Robotics Lab"
link: "https://generalroboticslab.github.io/Duke_Humanoid_V2_OpenSource/bringup/"
accessed: 2026-10-12
license: "Apache-2.0 (documentation declaration)"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Humanoid robot functional safety and certification", "Robot behaviour under latency and loss of link"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Duke Humanoid V2 — Bring-up and stop-layer implementation

## Provenance
Imported from `inbox/dot 2026-10-12/Duke Humanoid V2 Stop Layers - Documentation and Code Compared.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Primary bring-up acceptance section and pinned raw implementation constants/docstring/watchdog comments; no execution.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Full bring-up and software pages and operator runbook read; selected constants, failsafe functions and watchdog logic inspected in control/humanoid_real_env.py. No software executed, hardware tested or complete safety audit performed. Code pinned to [8ea1b6c3287c8b2edeca014e1e3565144d98c961](https://github.com/generalroboticslab/duke_humanoid_v2_deploy/blob/8ea1b6c3287c8b2edeca014e1e3565144d98c961/control/humanoid_real_env.py), September 3; retrieved main file identical.

Documentation identifies Apache-2.0 licensing. This note is an attributed analytical summary; no source instructions were executed.

- The importer checked the pinned code only. The dot's claim that current main was identical has not been checked here.
- Bibliographic/edition checks: Normalize kind documentation to webpage; page visibly dated 2026-09-22. Decode title escape. Prefer symbol/function references to draft line numbers, which differ in browser extraction.

## Facts
- Bring-up's acceptance-test section specifies nav 1 s / arm 0.5 s / gaze 2 s stream-silence responses. This is a prescribed check, not a published test-success dataset. Exact excerpt checked: "nav 1 s / arm 0.5 s / gaze 2 s" (Bring-up acceptance-test close, HTML line 183). [Read source](https://generalroboticslab.github.io/Duke_Humanoid_V2_OpenSource/bringup/). Source edition dated 2026-09-22; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Pinned code instead sets _GAZE_CMD_TIMEOUT       = 0.5 (named constant); _gaze_failsafe_step compares elapsed time with that constant (named function). Documentation and inspected implementation disagree on gaze timeout. Neither establishes which version runs on a particular robot. Exact excerpt checked: "_GAZE_CMD_TIMEOUT       = 0.5" (Pinned raw code near beginning, browser line 102). [Read source](https://raw.githubusercontent.com/generalroboticslab/duke_humanoid_v2_deploy/8ea1b6c3287c8b2edeca014e1e3565144d98c961/control/humanoid_real_env.py). Source edition dated 2026-09-22; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Primary developer artifacts provide unusually inspectable safety architecture and failure lessons. Their transparency deserves weight; an acceptance checklist, implementation comments and anecdotal incident history do not certify safety or estimate rare-event failure rates. The lab has incentives to demonstrate capability and encourage adoption. Library inference: assurance comparisons should record the deployed revision, response semantics, failure coverage and actual test results, rather than treating a timeout's existence as a verified safe stop. ^v1

## Summary
Inspecting both bring-up instructions and pinned control code reveals a gaze-timeout discrepancy. Stopping assurance needs the deployed revision and actual response, beyond an acceptance checklist.

Bring-up's acceptance-test section specifies nav 1 s / arm 0.5 s / gaze 2 s stream-silence responses. This is a prescribed check, not a published test-success dataset. Pinned code instead sets _GAZE_CMD_TIMEOUT       = 0.5 (named constant); _gaze_failsafe_step compares elapsed time with that constant (named function). Documentation and inspected implementation disagree on gaze timeout. Neither establishes which version runs on a particular robot.

Primary developer artifacts provide unusually inspectable safety architecture and failure lessons. Their transparency deserves weight; an acceptance checklist, implementation comments and anecdotal incident history do not certify safety or estimate rare-event failure rates. The lab has incentives to demonstrate capability and encourage adoption. Library inference: assurance comparisons should record the deployed revision, response semantics, failure coverage and actual test results, rather than treating a timeout's existence as a verified safe stop.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records.

## Key numbers
- Bring-up's acceptance-test section specifies nav 1 s / arm 0.5 s / gaze 2 s stream-silence responses. This is a prescribed check, not a published test-success dataset. (Checked fact f1.)
- Pinned code instead sets _GAZE_CMD_TIMEOUT       = 0.5 (named constant); _gaze_failsafe_step compares elapsed time with that constant (named function). Documentation and inspected implementation disagree on gaze timeout. Neither establishes which version runs on a particular robot. (Checked fact f2.)

## Methods and limits
- Importer reading: Primary bring-up acceptance section and pinned raw implementation constants/docstring/watchdog comments; no execution.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Gaze recovery is a rate-limited return toward home, described as parking the cameras (1140–1144); arm stream-loss recovery similarly returns toward default posture. These responses involve motion, not immediate de-energization. ^f3
- **Dot draft; not sampled in this import.** The arm watchdog promises latch a damped hold (2265), with qualified-feedback gating in 2295–2310. Its coverage is selective: the accompanying comments distinguish individual motor faults from whole-receiver stalls. This is not evidence that every loss-of-feedback condition is protected. ^f4
- **Dot draft; not sampled in this import.** The [operator runbook](https://github.com/generalroboticslab/duke_humanoid_v2_deploy/blob/main/control/docs/OPERATIONS.md), §1, states the planner dependency is not public at the time of release. Public hardware/control documentation therefore does not establish complete reproducibility of the demonstrated planning stack. ^f5
