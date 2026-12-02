---
type: source
kind: paper
title: "Cross-Modal Visuo-Tactile Representation Learning with Action Chunking Transformers for Contact-Rich Manipulation"
author: ["Liu, Yaohua","Fu, Rong","Gandomi, Amir H.","Fong, Simon","Zhang, Hengjun"]
issued: 2026-01-31
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.00514"
arxiv: "2602.00514"
accessed: 2026-10-14
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot hardware costs and manufacturing tradeoffs","Robot hand and tactile-sensor evaluation"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Cross-Modal Visuo-Tactile Representation Learning with Action Chunking Transformers for Contact-Rich Manipulation

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read v3 main text/tables. Title/authors changed since v1. Code/data unaudited.

## Who is behind it

Robotics academics across Macau and other institutions; Macau Science and Technology Development Fund support.

Draft’s assessment: Macau-funded robotics preprint. Useful prototype/ablation evidence; small evaluation constrains deployment claims.

## Facts

- One tactile finger costs “below 12 USD” in materials. Section III-A excludes actuator, robot, labour, shipping and fabrication tools; not a complete gripper price. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Hardware comparisons use teleoperation: “does not involve an autonomous grasping policy”. Section V-A. Higher grasp success is not autonomy. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Autonomous policies use 5,000 demonstration trajectories and “10 trials per task”. Section V-B. Five-task average completion is 30% vision-only, 42% with touch, 54% with contrastive pretraining. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

Authors credit aligned tactile representations for improved ACT performance. Moderate weight for these tasks; comparisons do not establish robot readiness. ^v1

Analyst: modular replacement lowers a maintenance barrier, but replacement convenience and wear-resistant materials do not measure service life. ^v2

## Summary

The paper combines a modular tactile gripper with representation learning that aligns external images and tactile camera observations. Contrastive pretraining supplies contact-sensitive features to an Action Chunking Transformer policy. Hardware grasp comparisons use human teleoperation; they characterize sensor configurations rather than autonomous competence. A separate imitation-learning experiment uses demonstrations across five manipulation tasks and a small evaluation for each policy. Touch improves average completion relative to vision alone, and pretraining improves it further, though most tasks remain far from dependable completion. The low material estimate covers one sensor finger and excludes the actuator, robot and fabrication labor. Replaceable skins and accessible components may ease prototyping, but no endurance or production-cost study establishes reliable scale deployment. An additional platform experiment is preliminary, with confusing percentage formatting. The paper supports the algorithmic contribution more strongly than its hardware durability language.

## Key numbers

- V-B:5000 demonstrations;10 trials/task;30%,42%,54% averages.

## Methods and limits

- No endurance test; TableIII USB ranking contradicts prose.

Draft’s additional limits: No quantified endurance test, production yield or maintenance cost. Failure persists under slippery contacts and occlusion. Table III's USB rankings conflict with nearby prose. Table VI labels fractions as percentages and does not clearly specify its trial denominator; avoid cross-platform claims.

## Source check — 2026-10-14

- f1: verified (Section III-A). Materials only; listed deployment costs excluded. [Primary passage](https://arxiv.org/html/2602.00514v3).
- f2: verified (Section V-A). Exact quotation and its immediate context hold. [Primary passage](https://arxiv.org/html/2602.00514v3).

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2602.00514).
- [Source edition / access route](https://arxiv.org/html/2602.00514v3).
