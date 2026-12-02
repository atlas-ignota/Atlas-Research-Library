---
type: topic
title: "System hazard analysis and coverage for AI"
areas: ["AI security and control"]
updated: 2026-11-06
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# System hazard analysis and coverage for AI

**Scope.** FMEA/STPA hazard identification, system boundaries, organizational feedback and validation of analysis coverage for learning-enabled and frontier-AI systems. Engineering assurance cases for AI safety retains argument quality, review, evidence acceptance and certification; AI assistance for assurance cases and hazard analysis covers AI-generated analyses.

**Read this first.** This organizes existing library source-note readings and attributed evidence transferred from [[Engineering assurance cases for AI safety]]. Their editions, sampling, attribution and reading limits remain attached. No primary publication, artifact or operational outcome was independently rechecked in this organizer run.

## Overview

- **Different analysis frameworks can find complementary omissions.** Sulaman and colleagues report a single-case FMEA/STPA comparison with different analysts, limiting a general superiority claim. [Sulaman f1-f2](../sources/AI%20security%20and%20control/2026-10-20/Comparison%20of%20the%20FMEA%20and%20STPA%20safety%20analysis%20methods%E2%80%93a%20case%20study.md)

- **Broader lifecycle coverage adds work without a measured accident-reduction result.** Qi and colleagues' 31-paper survey proposes DeepSTPA and records complexity and effort. [Qi f1-f2, v1](../sources/AI%20security%20and%20control/2026-10-20/STPA%20for%20Learning-Enabled%20Systems%20-%20A%20Survey%20and%20A%20New%20Practice.md)

- **A worked frontier-AI example is an illustration of method.** Mylius selects four unsafe control actions for a hypothetical internal agent, assuming prior protocol development; these are not an incident-frequency estimate or significance ranking. [Mylius f1-f2](../sources/AI%20security%20and%20control/2026-10-20/Systematic%20Hazard%20Analysis%20for%20Frontier%20AI%20using%20STPA.md)

- **Text-to-image hazard analysis can surface organizational feedback failures.** Rismani and colleagues call their FMEA/STPA work illustrative and validate it against existing literature, without a complete hazard baseline or measured mitigation effect. [Beyond the ML Model f1-f3](../sources/AI%20security%20and%20control/2026-11-05/Beyond%20the%20ML%20Model%20-%20Worked%20Hazard%20Analysis%20and%20Validation%20Limits.md)

## Facts

### Hazard-analysis coverage

- Sulaman et al.'s single-case FMEA/STPA comparison finds complementary omissions; different analysts limit generalization. [Sulaman 2017 f1-f2](../sources/AI%20security%20and%20control/2026-10-20/Comparison%20of%20the%20FMEA%20and%20STPA%20safety%20analysis%20methods%E2%80%93a%20case%20study.md)
- Qi et al.'s 31-paper survey proposes DeepSTPA; broader lifecycle/layer analysis adds complexity and effort, without measured accident reduction. [Qi 2023 f1-f2, v1](../sources/AI%20security%20and%20control/2026-10-20/STPA%20for%20Learning-Enabled%20Systems%20-%20A%20Survey%20and%20A%20New%20Practice.md)
- Mylius illustrates STPA on a hypothetical internal agent's deployment phase, assuming prior protocol development; four selected unsafe control actions are not a significance ranking. [Mylius f1-f2](../sources/AI%20security%20and%20control/2026-10-20/Systematic%20Hazard%20Analysis%20for%20Frontier%20AI%20using%20STPA.md)

- Rismani and colleagues apply FMEA/STPA to text-to-image development using input from fifteen artists and eight industry experts. Their illustrative analysis identifies potential feedback failures, including filter changes not reaching deployment in time, rather than observed incident frequencies. Validation compares findings with the existing literature, without comprehensive hazard ground truth, independent replication or measured post-mitigation improvement. [Beyond the ML Model 2023 f1-f3](../sources/AI%20security%20and%20control/2026-11-05/Beyond%20the%20ML%20Model%20-%20Worked%20Hazard%20Analysis%20and%20Validation%20Limits.md)

## Views

- Rismani and colleagues argue for analyzing organizational interactions and control feedback beyond the ML model. Their literature comparison does not calibrate hazard recall or establish controlled STPA superiority over FMEA. [Beyond the ML Model v1](../sources/AI%20security%20and%20control/2026-11-05/Beyond%20the%20ML%20Model%20-%20Worked%20Hazard%20Analysis%20and%20Validation%20Limits.md)

## Contradictions

- Complementary omissions in a single FMEA/STPA case do not resolve method superiority; different analysts and limited coverage baselines remain explicit. [Sulaman f1-f2](../sources/AI%20security%20and%20control/2026-10-20/Comparison%20of%20the%20FMEA%20and%20STPA%20safety%20analysis%20methods%E2%80%93a%20case%20study.md) [Beyond the ML Model f1-f3](../sources/AI%20security%20and%20control/2026-11-05/Beyond%20the%20ML%20Model%20-%20Worked%20Hazard%20Analysis%20and%20Validation%20Limits.md)

## Key numbers

- Qi and colleagues survey 31 papers; the proposed DeepSTPA practice does not come with measured accident reduction. [Qi f1-f2, v1](../sources/AI%20security%20and%20control/2026-10-20/STPA%20for%20Learning-Enabled%20Systems%20-%20A%20Survey%20and%20A%20New%20Practice.md)
- Text-to-image illustration: input from fifteen artists and eight industry experts. [Beyond the ML Model f1](../sources/AI%20security%20and%20control/2026-11-05/Beyond%20the%20ML%20Model%20-%20Worked%20Hazard%20Analysis%20and%20Validation%20Limits.md)

## Open questions

See the linked parent and neighbouring topics for existing agenda questions. No new Q-note was created.

## Gaps

Illustrations, surveys and one-case comparisons do not establish comprehensive hazard recall, relative method superiority or measured accident reduction.

## Sources
- [Beyond the ML Model: Applying Safety Engineering Frameworks to Text-to-Image Development](../sources/AI%20security%20and%20control/2026-11-05/Beyond%20the%20ML%20Model%20-%20Worked%20Hazard%20Analysis%20and%20Validation%20Limits.md) · tier 1 · paper · 2023
- [Comparison of the FMEA and STPA safety analysis methods–a case study](../sources/AI%20security%20and%20control/2026-10-20/Comparison%20of%20the%20FMEA%20and%20STPA%20safety%20analysis%20methods%E2%80%93a%20case%20study.md) · tier 1 · paper · 2017
- [STPA for Learning-Enabled Systems: A Survey and A New Practice](../sources/AI%20security%20and%20control/2026-10-20/STPA%20for%20Learning-Enabled%20Systems%20-%20A%20Survey%20and%20A%20New%20Practice.md) · tier 1 · paper · 2023
- [Systematic Hazard Analysis for Frontier AI using STPA](../sources/AI%20security%20and%20control/2026-10-20/Systematic%20Hazard%20Analysis%20for%20Frontier%20AI%20using%20STPA.md) · tier 3 · paper · 2025
