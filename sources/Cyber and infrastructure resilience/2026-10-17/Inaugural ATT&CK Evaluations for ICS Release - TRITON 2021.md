---
type: source
kind: post
title: "Inaugural ATT&CK Evaluations for ICS Release: TRITON"
author: ["Alexander, Otis"]
issued: 2021-07-19
publisher: "MITRE Engenuity"
link: "https://medium.com/mitre-engenuity/att-ck-evaluations-for-ics-round-1-triton-results-69e39a23da3f"
report-number: "AT0019"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS intrusion detection evaluation and deployment evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Inaugural ATT&CK Evaluations for ICS Release: TRITON

**Provenance.** Evaluation lead's original methodological account, found while tracing MITRE's 2021 ICS results. Article read through the browser; fetch-source returned HTTP 403. The historical results host no longer resolved; individual product screenshots were not recovered.

**Who is behind it.** MITRE ran the evaluation; participating vendors supplied their own defenders. This is the evaluator's account of its design, not an independent field trial.

## Facts
- Collaboration: "the vendor acts as the defender" (§ What Are ICS Evaluations). MITRE also guided vendors in interpreting adversary actions. As of July 2021; original methods. ^f1
- Rates were excluded: "False positive rate, false negative rate and detection rate" "were not collected" (§ What Was and Wasn't Evaluated). As of July 2021; original disclosure. ^f2
- Setup used a "three-week" baseline and "five-day" execution, with "Allen Bradley" equipment instead of Triconex (§ What was Unique). As of July 2021; original methods. ^f3

## Views
- Alexander argues incident reconstruction would benefit from OT monitoring; this is a counterfactual judgment about TRITON response, not a measured improvement. ^v1

## Summary
Five participants—Armis, Claroty, Dragos, Institute for Information Industry and Microsoft—received a TRITON-inspired emulation. Results characterize captured behavior and analyst context. They do not establish production alarm burden or detection probability.

## Methods and limits
Known-threat collaborative testing; limited user activity during baseline. No analyst-hours measurement reported. Keep executed substeps, captured telemetry and actionable alerts separate.
