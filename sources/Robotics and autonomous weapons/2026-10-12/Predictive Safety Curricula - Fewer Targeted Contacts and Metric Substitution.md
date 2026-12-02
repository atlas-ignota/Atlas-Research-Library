---
type: source
kind: paper
title: "Predictive Safety Curricula for Robust Legged Locomotion"
author: ["Ovinnikov, Ivan", "Sutter, Pascal", "Gehring, Christian", "Herrmann, Jordis"]
issued: 2026-09-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.37070"
accessed: "2026-10-12"
tier: 2
arxiv: "2609.37070"
version-read: "v1"
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Predictive Safety Curricula - Fewer Targeted Contacts and Metric Substitution.md"
csl-type: preprint
---

# Predictive Safety Curricula for Robust Legged Locomotion

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Abstract, curriculum mechanism and 3.4 hardware protocol/results passages.

**Who is behind it.** Own-platform developer evaluation; ANYbotics association supplied by draft, not affiliation audit here.

## Facts

- PSC reallocates experience while task reward and policy objective stay fixed. "task reward and policy-optimization loss unchanged" (Abstract; Method). As of 2026-09-29. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2609.37070v1). ^f1
- Across 3 matched seeds, shank contacts fall 29.0→10.7 per 100 crossings versusLP, while scuffs rise 14.3→29.0. "Foot scuffs increase relative to LP" (3.4; Table 5). As of 2026-09-29. Original: this source's own study, proposal or organizational report. [Source](https://arxiv.org/html/2609.37070v1). ^f2

## Views

- Authors advocate predicted safety costs for allocating training exposure to rare failures. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2609.37070v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

PSC reallocates training experience while leaving the task reward and policy-optimization loss unchanged (Abstract). The safety critic is discarded before deployment (§3.4); this is not a runtime shield. ANYmal-D hardware uses three matched seeds, 100 crossings each. Shank-positive crossings fall from 29.0 to 10.7 per hundred versus learning-progress sampling, but Foot scuffs increase from 14.3 to 29.0 (§3.4). Safety improvement is outcome-specific. A separate production staircase reports 0/50 shank-positive trials versus 33/50, with 50/50 versus 49/50 completion (Table 6: Shank-positive trials). Zero observed collisions does not establish zero population risk. Authors favor predicted safety exposure for allocating experience. Moderate evidence from matched simulations and repeated hardware trials; commercial authors test their own platform. The method only reweights exposed environment variables and relies on predefined safety costs. It does not discover all unmodeled hazards. Upper-tail versus mean ablations are variable across seeds, weakening claims of a uniquely superior risk statistic. ANYbotics preprint, partly EuroHPC-supported. Sequential policy testing and manual annotation leave possible measurement/order effects.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- 3 seeds×100 crossings (Table 5).
- Shank 29.0→10.7; scuff 14.3→29.0 per 100 versusLP (Table 5).

## Methods and limits

- Matched simulation-trained policies; sequential hardware tests; manual labels and predefined cost.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft facts confirmed against primary passages read this session.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2609.37070) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2609.37070, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
