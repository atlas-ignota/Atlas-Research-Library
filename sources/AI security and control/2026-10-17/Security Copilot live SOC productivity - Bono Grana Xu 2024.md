---
type: "source"
kind: "paper"
title: "Generative AI and Security Operations Center Productivity: Evidence from Live Operations"
author: ["Bono, James","Grana, Justin","Xu, Alec"]
issued: "2024-11-05"
publisher: "arXiv"
link: "http://arxiv.org/abs/2411.03116"
arxiv: "2411.03116"
accessed: "2026-10-17"
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["AI assistance for security incident response"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Generative AI and Security Operations Center Productivity: Evidence from Live Operations

**Provenance.** Primary Microsoft observational study, found by following the widely repeated 30% MTTR claim. Read the complete eight-page arXiv v2 PDF, dated November 13 2024; helper confirms work identity. [PDF](https://arxiv.org/pdf/2411.03116v2). Preserved as Security Copilot live SOC productivity - Bono Grana Xu 2024 - Full text.

**Who is behind it.** All three authors are affiliated with Microsoft Corporation. The vendor controls the product and telemetry and benefits commercially from the result. This is a preprint, not an independently replicated field experiment; no outside funding or independent evaluation is stated in the inspected paper.

## Facts

- The source uses Defender XDR metadata for March 3–August 30 2024. Its incident clock starts when an analyst first opens an incident and ends when it is marked resolved: “the time an incident is first opened by an analyst” (§2, p. 3). This is neither detection-to-response nor measured active analyst labor. Original telemetry analysis, as reported November 2024. ^f1
- The main cohort contains 89 adopting and 88 non-adopting organizations, 95,522 resolved incidents: 52,698 treated and 42,824 control. Organizations need at least 200 Copilot executions and 15 observations before and after adoption; the main analysis only includes incidents “resolved within 12 hours after opening” (§2.1, p. 4). Treatment begins at first organizational use, not verified use on each incident. Original November 2024 analysis. ^f2
- The modeled month 3-or-later association is a 30.13% reduction in MTTR relative to matched non-adopters; month 1 and 2 estimates are not statistically significant (§3, p. 5). The paper calls this “three months post adoption”. Its reported p-value is.0487; uncertainty is substantial. Original November 2024 result, not a randomized causal effect. ^f3
- Appendix A, p. 8 reports pre-treatment MTTR 58 minutes for adopters and 53 for controls; controls 52 minutes in the third post-treatment month. No corresponding unadjusted treated post-treatment mean is supplied there. Do not manufacture minutes saved by multiplying 58 by 30.13%. Original November 2024 descriptive baselines. ^f4

## Views

- Bono, Grana and Xu interpret the delayed gain as compatible with learning/integration, while explicitly allowing other explanations (§3). They warn that budget, staffing, training and other tools can co-vary with adoption; customers who expect greatest benefit may disproportionately buy Copilot (§4). ^v1

## Summary

The study combines propensity matching on organizational characteristics/product seats with a difference-in-differences model of logged incident duration, controlling for calendar time and incident characteristics. Unlike the earlier Microsoft controlled tasks, it observes real operational incidents across many organizations. Its estimate is conditional on adoption, sufficient usage and an incident being resolved within the specified window. The terminal event is a workflow status, without an independent determination that an attacker was contained or remediation succeeded.

## Key numbers

- 89 adopters; 88 controls; 95,522 incidents; main inclusion window≤12 hours (§2.1, p. 4).
- 30.13% modeled reduction in month 3-or-later (§3, p. 5); pre-treatment means 58/53 minutes (Appendix A, p. 8).

## Methods and limits

Nonrandom adoption and unobserved confounding prevent causal identification. Closed-incident filtering excludes long and unresolved cases. The paper measures no accuracy, false-negative rate, independently verified resolution, or change in incident mix after adoption sufficient to validate resolution quality. Alternative specifications generally retain the direction but not uniformly conventional significance (§3.1). Model output concerns elapsed status time, not a per-alert human labor stopwatch.
