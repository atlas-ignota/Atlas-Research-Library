---
type: source
kind: post
title: "Highlighting the Importance of Detection Context using the ATT&CK Evaluations for ICS Results"
author: ["Alexander, Otis"]
issued: 2021-08-19
publisher: "MITRE Engenuity"
link: "https://medium.com/mitre-engenuity/detection-context-using-the-ics-results-2386f2197c34"
report-number: "AT0021"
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

# Highlighting the Importance of Detection Context using the ATT&CK Evaluations for ICS Results

**Provenance.** MITRE evaluation lead's original analysis of the ICS round, found through the release account. Entire article read in browser; fetch-source returned HTTP 403.

**Who is behind it.** Evaluator assessing its own programme, while identifying shortcomings in participants' products. No independent analyst-performance experiment.

## Facts
- Visibility counts "either an analytic or telemetry detection" (opening). As of August 2021; original metric definition. ^f1
- MITRE observed correlation only "across a single data source" (§ Our Dream Versus Reality), without host/network, system-to-system or process-state correlation. As of August 2021; evaluator observation. ^f2
- Platforms supplied no "high-level explanations of impacts" (§ Our Dream Versus Reality). As of August 2021; original qualitative result. ^f3
- Later destructive actions increasingly received "telemetry and none" categories (§ An Adversary Emulation). As of August 2021; original qualitative result, not a numerical miss rate. ^f4

## Views
- Alexander argues standard engineering actions need context to become meaningful alerts; otherwise users may ignore them. ^v1

## Summary
Examples include plink tunneling (4.B.1/4.B.2/4.C.1) and masqueraded engineering software issuing CIP requests (19.B.1/20.A.1/20.A.2). Individual observations existed without a combined explanation. High visibility therefore need not mean an analyst recognizes an attack.

## Methods and limits
Qualitative interpretation of the known scenario. No timed analyst trial, false-alarm denominator or measured triage hours.
