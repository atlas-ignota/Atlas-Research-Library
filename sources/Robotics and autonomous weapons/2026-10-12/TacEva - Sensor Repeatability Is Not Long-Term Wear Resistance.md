---
type: source
kind: paper
title: "TacEva: A Performance Evaluation Framework for Vision‐Based Tactile Sensors"
author: ["Cong, Qingzheng", "Oh, Steven", "Fan, Wen", "Luo, Shan", "Althoefer, Kaspar", "Zhang, Dandan"]
issued: 2026-02-11
publisher: "Advanced Intelligent Systems"
link: "http://dx.doi.org/10.1002/aisy.202501179"
accessed: "2026-10-12"
tier: 2
doi: "10.1002/aisy.202501179"
areas: ["Robotics and autonomous weapons"]
topics: ["Robot hand and tactile-sensor evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/TacEva - Sensor Repeatability Is Not Long-Term Wear Resistance.md"
license: "http://creativecommons.org/licenses/by/4.0/"
csl-type: journal-article
oa-url: "https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/aisy.202501179"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# TacEva: A Performance Evaluation Framework for Vision-Based Tactile Sensors

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Publisher article opening, calibration and§3.7/4.1/4.8

**Who is behind it.** Researchers affiliated with Imperial College London, Waseda, King's College London and Queen Mary University of London; framework creators evaluate selected sensors.

## Facts

- Four tactile-sensor designs are evaluated using a common ResNet-18 calibration baseline. "ResNet-18" (Calibration and §4.1). As of 2026-02-11. Original source account. [Source](https://advanced.onlinelibrary.wiley.com/doi/10.1002/aisy.202501179). ^f1
- Repeatability samples 100 surface locations with ten repeated trials per location/depth; this measures variability rather than wear-out life. "10 repeated trials" (§3.7.2). As of 2026-02-11. Original source account. [Source](https://advanced.onlinelibrary.wiley.com/doi/10.1002/aisy.202501179). ^f2

## Views

- The supplied draft attributes the following assessment to the named source authors: Qingzheng Cong and colleagues recommend matching tactile-sensor metrics to task requirements rather than identifying one universal winner. The draft treats the framework as a comparison of calibration, robustness and repeatability, not proof of industrial lifetime. This attribution was not resampled in this pass. [Source](https://advanced.onlinelibrary.wiley.com/doi/10.1002/aisy.202501179). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

Four sensor architectures share a ResNet-18 calibration backbone. Authors explicitly distinguish a consistent baseline from each sensor's best achievable performance. Repeatability uses 100 random surface points and 10 repeated trials per point/depth. This measures output variability, not lifetime to wear-out or industrial mean time between failures. ViTacTip operates over 3.5mm indentation and about 0.7N, while comparators use 1mm and above 2N. Section 4.8: narrower force range. Lower absolute force variability therefore should not be interpreted as unconditional superiority under matched load. Authors propose matching sensor metrics to task demands rather than a universal winner. Useful middle-layer comparison of calibration, location/lighting robustness and repeatability. Their mapping to manipulation needs is an interpretation; extending evaluation to real robotic manipulation is explicitly future work. Journal research article; Imperial funding, no declared conflicts. Source-selected sensors and shared inference model limit generalization. Pair with accelerated abrasion/endurance studies; neither dataset alone establishes factory lifetime or manufacturing cost curves. The draft distinguishes measurements, author interpretations and analyst qualifications rather than treating them as interchangeable evidence.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification.

## Key numbers

- Quantitative values and their locations are recorded in the two Facts above; no additional draft numbers are asserted here.

## Methods and limits

- Only the identified source passages were sampled; no code, underlying data or independent replication was checked.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Four sensors and repeatability protocol match; repeatability is distinct from endurance.

Bibliography and retraction status await the Claude bib pass; identifiers have not been registry-verified by this Codex importer.
