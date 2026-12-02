---
type: source
kind: report
title: "2015 Trustwave Global Security Report"
author: ["Trustwave"]
issued: 2015
publisher: "Trustwave"
link: "https://www.trustwave.com/hubfs/Web/Library/Documents_pdf/13167_2015-trustwave-global-security-report.pdf"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Cyber intrusion discovery and response-time measurements"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 2015 Trustwave Global Security Report

**Provenance.** Primary forensic case-series report found in searches for measured containment tails. Parent read data sources and Compromise Duration, especially the detection-to-containment paragraph (PDF page 25; report section pp.23–24).

**Who is behind it.** Trustwave SpiderLabs, a commercial security and incident-response provider. Its own investigated cases, concentrated in retail, payment and e-commerce environments. Observed forensic evidence, with customer selection and a vendor interest; not an independent audit or current cloud-GPU sample.

## Facts

- Detection-to-containment spans −34 to 174 days, with median seven: “to 174 days, with a median of seven days” (Compromise Duration, PDF page 25). Original 2014 cases. Negative intervals include attackers leaving before discovery. ^f1
- Containment is when records “no longer remain exposed” (definition, PDF page 24). Original report endpoint; fixing the enabling weaknesses may continue afterward. ^f2
- The overall report covers “574 compromised locations” (Data Sources, PDF page 5), across 15 countries in 2014. Original investigated sample; this is not the disclosed denominator for complete containment timestamps. ^f3

## Views

- Trustwave interprets faster containment among internally detected breaches as evidence of stronger security capability (Self Detected vs Externally Detected). Observational comparison; no adjustment proving a causal benefit from its services. ^v1

## Summary

This is one of the few retained primary reports that actually separates discovery from containment and supplies an observed upper extreme. It narrows the earlier library gap, but the evidence should retain its age, sector mix and vendor provenance. The maximum is an observation in a selected case series, not a guaranteed upper bound on other incidents.

The endpoint limits its use. Ending exposure of records need not mean ending computation, removing every persistence mechanism or revoking every copied credential. The report itself distinguishes containment from repairing the weaknesses that allowed the compromise. Its negative values further show that this is an elapsed relationship between incident milestones rather than a pure analyst-response stopwatch: some incidents ended before anyone discovered them.

A comparison with a covert AI workload should therefore ask whether discovery causes an action that removes an indispensable dependency. If an intruder has already left, an elapsed exposure interval says little about the defender's ability to act. If a workload survives locally, data-exposure containment may offer little protection from continued execution.

The missing timing denominator and unresolved-case handling prevent reliable percentile reconstruction. The report can support the claim that containment sometimes took months in those investigations. It cannot establish the expected or extreme latency of a prepared research laboratory responding to a frontier-model alert.

## Key numbers

- Detection to containment: median 7 days; observed range −34 to 174 (^f1).
- Overall investigated locations: 574 in 15 countries (^f3).
- Same duration section: intrusion-to-containment median 111 days, maximum 1,692; this is a different clock.

## Methods and limits

Investigators recovered intrusion, detection and containment dates wherever possible. Timing sample size and censoring are unstated. Date-level precision; dated 2014 cases; no GPU or research-compute stratum, workload-stop certification or P90/P99.
