---
type: source
kind: paper
title: "Safety-Critical Whole-Body Control for Humanoid Robots via Input-to-State Safe Control Barrier Functions"
author: ["Lee, Kwanwoo","Park, Sanghyuk","Park, Gyeongjae","Kim, Myeong-Ju","Park, Jaeheung"]
issued: 2026-05-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.25546"
arxiv: "2605.25546"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Learned humanoid safety monitors and fallback validation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Safety-Critical Whole-Body Control for Humanoid Robots via Input-to-State Safe Control Barrier Functions

## Provenance

Imported from the dot draft `SafeWBC - Bounded Disturbance Guarantees Still Depend on Tuning and Feasibility.md`. Two quoted fact blocks were independently checked in [retrieved source text](https://arxiv.org/pdf/2605.25546); further analysis remains inherited, unreviewed dot reading.

## Who is behind it

The dot read introduction, selected safety-transfer formulation and results/conclusion, pp.1–2,5–12; proofs/code not audited. Seoul National University/Hyundai research preprint. Journal template and placeholder DOI do not establish publication. Developer evaluation.

## Facts

- Page 6 says the constraint ensures invariance of an "enlarged safe set"; original geometric safety is not unconditional. (As published; original-source text checked 2026-10-14.) ^f1

- Page 7 warns slack-variable relaxation "may no longer guarantee safety in general." (As published; original-source text checked 2026-10-14.) ^f2

## Views

- Lee, Park, Park, Kim, Park / source view and reader assessment: Authors argue a velocity-level safety filter plus dynamic whole-body tracking improves robustness to model mismatch. Simulation increases masses 20%; hardware mass differs about 6% from its model. These tests do not cover arbitrary disturbances. Weight and confidence judgments are the dot reader's; no separate author confidence estimate was extracted. ^v1

## Summary

The dot read introduction, selected safety-transfer formulation and results/conclusion, pp.1–2,5–12; proofs/code not audited. Seoul National University/Hyundai research preprint. Journal template and placeholder DOI do not establish publication. Developer evaluation.

Page 6 says the constraint ensures invariance of an enlarged safe set; original geometric safety is not unconditional.

Page 7 warns slack-variable relaxation may no longer guarantee safety in general.

Authors argue a velocity-level safety filter plus dynamic whole-body tracking improves robustness to model mismatch. Simulation increases masses 20%; hardware mass differs about 6% from its model. These tests do not cover arbitrary disturbances.

conservative parameter tuning is part of the assurance claim, not incidental implementation. Feasibility was observed on a redundant platform, not guaranteed across conflicting constraints. QR-marker obstacle tracking and sphere/capsule geometry simplify perception. Demonstrations cannot establish rare-event reliability; barrier satisfaction depends on geometry, state estimation and tracking assumptions. Authors acknowledge terrain-height/friction uncertainty can still cause loss of balance.

## Key numbers

- Page 6 says the constraint ensures invariance of an "enlarged safe set"; original geometric safety is not unconditional. (Facts f1)

- Page 7 warns slack-variable relaxation "may no longer guarantee safety in general." (Facts f2)

## Methods and limits

Analyst: conservative parameter tuning is part of the assurance claim, not incidental implementation. Feasibility was observed on a redundant platform, not guaranteed across conflicting constraints. QR-marker obstacle tracking and sphere/capsule geometry simplify perception. Demonstrations cannot establish rare-event reliability; barrier satisfaction depends on geometry, state estimation and tracking assumptions. Authors acknowledge terrain-height/friction uncertainty can still cause loss of balance.

This import samples two fact blocks and does not independently reproduce the data, proofs, code, or all inherited interpretations.

## Source check

Checked ^f1 and ^f2; other draft fact blocks are omitted. Bibliography follows the registered work where an identifier exists.

