---
type: source
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
status: unreviewed
standing: noncanonical
kind: report
title: "Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile"
author: ["National Institute of Standards and Technology (US)"]
issued: 2024-07-26
publisher: "National Institute of Standards and Technology (U.S.)"
link: "https://doi.org/10.6028/NIST.AI.600-1"
doi: "10.6028/nist.ai.600-1"
report-number: "NIST AI 600-1"
tier: 2
bib: verified
retracted: false
---

# Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile

**Provenance.** Final July 2024 GAI profile, distinct from the shared general AI Risk Management Framework - NIST note. Parallel reader checked publication page and Measure table; main reader checked MS-2.7. Helper supplied corporate authorship; PDF/page supply the full title omitted in helper metadata.

**Who is behind it.** NIST risk-management guidance with a multidisciplinary author team. Voluntary guidance does not certify a provider or filter.

## Facts

- MS-2.7-007 includes "data poisoning" in AI red-team assessments (printed p.33/PDF p.37). As of July 2024; original suggested action. ^f1
- MS-2.7-008 says "Verify fine-tuning does not compromise safety and security controls." (same table/page). Original normative text; July 2024. ^f2
- MS-2.7-005 suggests measuring "false positives and false negatives" for content provenance (same table/page). Original guidance; July 2024; not a reported poisoning-detector measurement. ^f3

## Views

- NIST proposes effectiveness metrics for access attempts, bypasses, penetrations and provenance verification, alongside regular reassessment (MS-2.7-004/009). It offers no universal passing threshold. ^v1

## Summary

This profile translates broad AI risk management into suggested actions for generative systems. The relevant Measure table explicitly includes poisoning red teams, safety preservation under fine-tuning and metrics for security and provenance. It does not publish the results of a lab assessment.

The most useful feature is the separation of an action from the evidence that would establish its success. A provider can adopt a recommendation without knowing its residual failure rate. Likewise, counting blocked access attempts is useful operational telemetry but does not establish the fraction of malicious training contributions admitted. A proposal should therefore identify the intended claim and the denominator before choosing a metric.

The table's provenance measures also require careful interpretation. Measuring whether a signature or watermark is recognized can support provenance assurance; it cannot be substituted for identifying hidden behavioral payloads. False-positive costs matter for each kind of detector, but the classifier and its target label must be named. The suggested fine-tuning check provides a reason to examine the resulting model after sample screening, rather than stopping at accepted inputs.

The profile can support a reproducible assessment design and reporting template. It leaves the adversary, target pipeline, budget, audit access and pass criteria to the concrete engagement. Such an engagement would turn broad compliance language into reviewable observations without attributing unreported implementations to NIST.

## Key numbers

- AI 600-1, July 2024 final edition; 64 PDF pages.
- Core red-team and fine-tuning actions: MS-2.7-007/008, printed p.33.

## Methods and limits

Risk-profile synthesis; no empirical curation test. The publication page was updated in April 2026, but the read PDF remains the July 2024 edition.
