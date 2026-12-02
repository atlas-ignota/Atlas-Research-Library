---
type: source
kind: report
title: "Mock Safety Analysis and Evaluation of Machine Learning-Based Condition Monitoring in an Advanced Reactor"
author: ["Vilim, Rick","Munson, Art","Dennis, Matt"]
issued: 2026-03-12
publisher: "Argonne National Laboratory; Sandia National Laboratories; U.S. Nuclear Regulatory Commission"
link: "https://www.nrc.gov/docs/ML2607/ML26078A089.pdf"
report-number: "ML26078A089"
accessed: 2026-10-19
tier: 1
areas: ["AI security and control"]
topics: ["Nuclear AI regulatory readiness and sandbox reviews"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Mock Safety Analysis and Evaluation of Machine Learning-Based Condition Monitoring in an Advanced Reactor

**Provenance.** Presentation at the March 12, 2026 NRC AI Symposium, found by following the official workshop archive’s NRC AI Tabletop Draft Report Review link. Read all fifteen slides. The title and goals explicitly describe a mock submission; a press account suggesting a full regulatory review was used only as a lead.

**Who is behind it.** Argonne supplied the applicant team; Sandia supplied the evaluation team; NRC staff participated. The national laboratories have relevant engineering and assurance expertise and an interest in demonstrating the value of their research. This is a readiness exercise with a developer/evaluator split, not an operating-reactor license decision.

## Facts

- The stated exercise goal is a mock review of a safety application. "Prepare and evaluate a mock submission of an AI/ML safety application" (slide 2). As of 2026-03-12; original exercise description. ^f1
- Argonne is the applicant team and Sandia the evaluator in this exercise. "SNL Evaluation Team" (slide 2). As of 2026-03-12; original team assignment, alongside ANL Applicant Team. ^f2
- The selected sodium-purification system is explicitly safety significant; METL is an experimental semi-scale facility, not a licensed power reactor in this presentation. "SODIUM PURIFICATION: A SAFETY SIGNIFICANT SYSTEM" (slide 4; METL description on the same slide). As of 2026-03-12; original test-case scope. ^f3
- The monitoring approach calibrates a physics model to training data and ranks possible component and sensor faults. "A probabilistic reasoning framework then generates a likelihood ranking of faults" (slide 6). As of 2026-03-12; original PRO-AID method description. ^f4

## Views

- Vilim, Munson and Dennis argue that safety requirements should follow significance of failure and autonomy, and that physics-based models made correctness easier to check. They emphasize data lineage and early agreement on evidence acceptance criteria (slides 11–12), without quantified confidence. ^v1
- They propose an AI-specific review plan, work on controlled model updates, human-task effectiveness and automation bias, and risk-informed qualification using plant probabilistic risk assessment (slides 14–15). They describe adaptive models as an open challenge; these are proposed next steps, not issued requirements. ^v2

## Summary

The exercise creates an applicant/evaluator interaction around PRO-AID condition monitoring for an advanced-reactor sodium-purification application. Argonne prepared the mock application, Sandia evaluated it, and NRC staff participated. The test context is METL, an experimental sodium facility. The presentation explicitly calls the selected system safety significant, but it does not grant PRO-AID permission to operate a nuclear plant or replace a protection function.

PRO-AID combines physics-based system modelling, calibration against training data, uncertainty and probabilistic fault reasoning. Its output is a ranked set of component and sensor faults. The evaluator’s questions extend well beyond predictive accuracy: how the data were split, how physics components were verified, whether uncertainty is calibrated, how thresholds and priors are selected, when recalibration is needed, and how outputs interact with maintenance procedures.

The reported lessons concern reviewing the whole application, standardizing terminology, retaining data lineage and establishing readiness checks before detailed evaluation. Future work includes a review plan, controlled updates, human factors and plant risk analysis. These are useful concrete examples of review questions and an institutional trial of the process. They do not establish a completed licensing review, regulatory approval or observed safe deployment. The presentation refers to a draft report; this session did not obtain a final report or an NRC licensing decision arising from the exercise.

## Key numbers

- Fifteen presentation slides; exercise roles are applicant, evaluator and NRC participants (slide 2).
- No approved safety-function count, reliability probability or field operating-hour denominator is supplied.

## Methods and limits

Public presentation about a mock process, without the complete application, requests for information, evaluation report or a commercial-plant operating record. The word safety significant describes the chosen application, not certification of the AI component.
