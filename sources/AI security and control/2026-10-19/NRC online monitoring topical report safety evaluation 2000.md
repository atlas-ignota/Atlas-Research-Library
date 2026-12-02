---
type: source
kind: report
title: "Safety Evaluation by the Office of Nuclear Reactor Regulation: Application of On-Line Performance Monitoring to Extend Calibration Intervals of Instrument Channel Calibrations Required by the Technical Specifications, EPRI Topical Report TR 104965"
author: ["U.S. Nuclear Regulatory Commission"]
issued: 2000-07-24
publisher: "U.S. Nuclear Regulatory Commission"
link: "https://www.nrc.gov/docs/ML0037/ML003734509.pdf"
report-number: "ML003734509; TAC M93653"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Nuclear AI regulatory readiness and sandbox reviews"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Safety Evaluation by the Office of Nuclear Reactor Regulation: Application of On-Line Performance Monitoring to Extend Calibration Intervals of Instrument Channel Calibrations Required by the Technical Specifications, EPRI Topical Report TR 104965

**Provenance.** NRC acceptance letter and enclosed safety evaluation, located through the 2025 AI working-group presentation’s explicit accession number. Read the letter, system description, algorithm scope and conclusion. Also checked the NUREG/CR-6895 Volume 1 publisher abstract, which repeats the exclusion of algorithm endorsement. The letter contains inconsistent November 1998/1999 report references; this note dates the NRC decision itself.

**Who is behind it.** NRC Office of Nuclear Reactor Regulation evaluation of an EPRI industry topical report. This is an actual generic acceptance with conditions and retained plant-specific review, unlike a strategy or sandbox. EPRI sought changes to calibration requirements and had a commercial/operational interest in acceptance.

## Facts

- The July 24, 2000 review excluded both algorithms and their software. "The two algorithms included in the topical report were not in the scope of the staff review." (acceptance letter, PDF p. 1). As of 2000-07-24; original NRC decision scope. ^f1
- One described option, MSET, learns its empirical model from training data, making this relevant historical machine-learning-adjacent review experience. "Modeling is based entirely on data collected during training." (§2.0, printed p. 2, PDF p. 5). As of 2000-07-24; original description of the submitted approach, not endorsement of its algorithm. ^f2
- The system would assess calibration and operability of safety-related instruments as measuring and test equipment, rather than control a reactor directly. "monitor calibration and operational status of safety-related instruments" (§1.0, PDF p. 4). As of 2000-07-24; original reviewed application scope. ^f3
- Changing the technical-specification calibration frequency still required a plant licence amendment. "will require a license amendment" (acceptance letter, PDF p. 1). As of 2000-07-24; original retained approval gate. ^f4
- The evaluation expressly disclaims algorithm endorsement. "The staff did not review, and does not endorse, either of the two algorithms or the associated software." (§5.7, printed p. 20, PDF p. 23). As of 2000-07-24; original NRC scope restriction. ^f5

## Views

- NRC staff judges the generic monitoring concept acceptable and potentially useful for earlier degradation detection and preventive maintenance, while requiring applicable conditions to be addressed in each calibration-frequency amendment (§6, printed p. 21). This is a qualified regulatory conclusion, not approval of MSET or another AI model. ^v1

## Summary

EPRI sought generic acceptance of using online instrument-performance information to extend calibration intervals. The NRC accepted the generic concept but deliberately left algorithm and software choice outside its review. The document describes both redundant-channel averaging and MSET, whose model is built from training data. Modern NRC staff later cite this evaluation as historical machine-learning review experience; the original decision’s restriction is essential to interpreting that claim.

The application concerns safety-related instrumentation, including calibration and operability assessment. It is an analytical and test-equipment role, not authorization for a learned controller to act on the plant. The proposed equipment would collect data non-intrusively, with subsequent analysis. When monitoring results were used to relax required calibration frequency, a plant-specific licence amendment was still necessary.

The conditions include quality assurance, configuration control and functional testing of the chosen algorithm and software. The acceptance letter also retains applicability checks when the report is referenced by a plant. Thus this is real regulatory acceptance in a safety-related maintenance context, but at the level of a generic method and its conditions. It cannot support a headline that NRC approved a particular AI model, autonomous operations or a complete plant deployment. [[NRC AMS online monitoring safety evaluation 2021]] documents a later, more specific monitoring-method review.

## Key numbers

- Decision dated July 24, 2000 (letter and §6).
- Two algorithms described but excluded from endorsement (§2 and §5.7).
- Fourteen numbered requirements culminate in the functional-test requirement (§5.7, p. 20); no AI reliability probability is established.

## Methods and limits

Selected decision sections read, not independent replication of EPRI technical evidence. Generic topical-report acceptance does not show that any named plant later obtained an amendment or used an AI model. The distinction between the described learned technique and the actual endorsed scope is explicit.
