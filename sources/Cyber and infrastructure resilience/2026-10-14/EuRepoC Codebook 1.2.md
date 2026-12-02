---
type: "source"
kind: "dataset"
title: "Codebook European Repository of Cyber Incidents (EuRepoC) 1.2"
author: ["European Repository of Cyber Incidents"]
issued: 2023
publisher: "European Repository of Cyber Incidents"
link: "https://eurepoc.eu/wp-content/uploads/2023/07/EuRepoC_Codebook_1_2.pdf"
tier: 2
bib: "page"
accessed: "2026-10-14"
retracted: false
areas: ["Cyber and infrastructure resilience"]
topics: ["Measuring cyber deterrence and national capacity"]
found-by: "codex-1"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
---

# EuRepoC Codebook 1.2

**Provenance.** May 2023 codebook linked by EuRepoC's methodology page and followed from the SWP study. Read general inclusion criteria and technical intensity definitions, especially pp. 1 and 11–13. This note covers that edition; later live project scope is not silently projected backward.

**Who is behind it.** EuRepoC is an academic cyber-incident repository developed by European research institutions. Its technical, political and legal coding reflect an explicit policy-relevant remit. It is also the dataset behind Bendiek/Hemmelskamp's evaluation; those are not independent incident measurements. No funder or license is stated in the codebook sections read.

## Facts

- Foiled operations are "only included if the targeted networks have been at least infiltrated at some time" (General remarks, p. 1). As of May 2023; original inclusion rule. Blocked pre-intrusion attempts are therefore outside this collection. ^f1
- Five realized-effect components sum to a "maximum score 10" (§38, p. 12), then receive a target/effect multiplier. As of May 2023; original intensity coding. ^f2
- The 1.5 multiplier depends on "widespread disruption of services" critical to social functioning (§39, p. 12), not simply the label critical infrastructure. As of May 2023; original conditional rule. ^f3

## Views

- The project chooses CIA-triad compromise as the minimum observable event and policy-relevant effects as the basis for intensity (pp. 1, 11–13). This defines its research object; it does not claim all attempted adversary operations are captured. ^v1

## Summary

EuRepoC is a useful broader comparison to rival-dyad DCID because its inclusion criteria encompass political targets, political aims and attributed state or proxy activity. However, it cannot repair the precise attempt-denominator problem. The codebook expressly requires at least prior infiltration for a thwarted operation to qualify. An attempted intrusion rejected at the boundary will not appear solely because its intended goal was strategically serious.

Its intensity score adds data theft, disruption, hijacking and spatial/temporal physical effects. Sensitive or classified theft is distinguished from less sensitive data. Disruption and physical duration use a 24-hour division. Hijacking without observed misuse can receive a lower score than hijacking used to cause effects. A conditional multiplier applies to widespread disruption of socially critical functions, producing the weighted measure.

These definitions are appropriate for measuring reported consequences but also make the dependent variable responsive to successful defense and recovery. A resilient state can receive a lower intensity score because the same attempted operation produces shorter disruption. That outcome is mitigation; it need not imply any change in attacker decisions.

Its wider political remit and evolving scope need explicit edition and extraction dates. Neither a cross-database union nor a higher-quality coding process can supply operations never detected or publicly reported.

## Key numbers

- Codebook version 1.2, May 2023 (cover).
- Five components scored 0–2; unweighted maximum 10; conditional multiplier 1.5 (pp. 11–12).
- Short/long duration threshold 24 hours (pp. 11–12); weighted scale reaches 15 (p. 13).

## Methods and limits

- Scope here is the documented edition. Current methodology also reports a critical-infrastructure scope expansion in February 2023; temporal comparisons require a consistent eligibility rule.
- Infiltration is an inclusion threshold, creating selection on technical success before full-objective success.
- Protective precautionary shutdowns are excluded from direct disruption coding (§34).
- Effects and political importance interact in the weighted score. Lower scores cannot be interpreted as fewer attempted serious attacks.
- No attack-frequency or resilience estimate is presented in this codebook.
