---
type: source
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
status: unreviewed
standing: noncanonical
kind: standard
title: "Securing Artificial Intelligence (SAI); Baseline Cyber Security Requirements for AI Models and Systems"
author: ["ETSI Technical Committee SAI"]
issued: 2025-12
publisher: "ETSI"
link: "https://www.etsi.org/deliver/etsi_en/304200_304299/304223/02.01.01_60/en_304223v020101p.pdf"
report-number: "ETSI EN 304 223 V2.1.1"
tier: 2
bib: page
retracted: false
---

# ETSI EN 304 223: Baseline Cyber Security Requirements for AI Models and Systems

**Provenance.** Final European Standard V2.1.1, December 2025; parallel reader checked clauses 5.2.1–5.2.5 and publication directory. Main reader checked quoted provisions and reproduction notice.

**Who is behind it.** ETSI's SAI technical committee sets baseline requirements. A standard's requirements establish neither lab adoption nor independent test results.

**Reproduction limit.** P.2 permits reproduction only "except as authorized by written permission of ETSI." No full text was made.

## Facts

- Provision 5.2.1-4.1 says developers/custodians/operators shall "apply checks and sanitisation to data and inputs" (p.12), including later feedback/continuous-learning revisions. As of December 2025; original requirement. ^f1
- Clause 5.2.4 requires an "audit trail" of training-data collection (p.13). Original requirement; December 2025. ^f2

## Views

- ETSI requires access-control evaluation and dedicated development/tuning environments, and pre-release security assessments; independent security testers are recommended rather than mandatory (5.2.2/5.2.5, pp.12–14). ^v1

## Summary

This standard sets a lifecycle baseline covering data handling, development environments, provenance documentation and security testing. It specifies checks on training inputs and expects those checks to recur when models are revised. Its audit-trail requirement supplies a retrospective investigation hook.

An assertion of compliance should be examined against a specific model and development stage. Without that scope, a broad assurance statement gives little information about the boundary a poisoning project would attack.

The distinction between required assessments and recommended independent testers matters. Neither provision guarantees that an adaptive adversary examined the deployed data filter. An internal assessment might focus on ordinary infrastructure threats, or on model outputs after training. The eventual report needs to state the attacker permissions, inputs tested, admission decisions, training effects and investigation outcomes.

This is also a useful reminder to check editions. Earlier UK code pages describe a future standards effort; the final European Standard already exists. Its presence supplies a current normative baseline while leaving operational adoption and effectiveness to be established empirically. The permission notice prevents this lane from creating a full-text library copy; the official PDF remains the reference.

## Key numbers

- V2.1.1; December 2025; 16 PDF pages.
- Data/input controls and pipeline controls p.12; collection audit trail p.13; assessment clauses pp.13–14.

## Methods and limits

Normative standard, not a comparative experiment or mandatory law for every lab. No poisoning recall, independent audit verdict or implementation census.
