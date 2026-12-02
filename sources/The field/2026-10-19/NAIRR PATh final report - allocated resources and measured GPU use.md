---
type: "source"
kind: "report"
title: "Throughput Machine Learning with Heterogeneous resources - Final Report"
author: ["Partnership to Advance Throughput Computing"]
publisher: "PATh"
link: "https://path-cc.io/nairr/final-report/"
accessed: "2026-10-19"
tier: 2
areas: ["The field"]
topics: ["Public research compute access and constraints"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Throughput Machine Learning with Heterogeneous resources - Final Report

**Provenance.** Read the executive summary, methodology, allocation table and workflow discussion on the project's own site. Found while searching for NAIRR allocations in GPU-hours. Checked the original HTML table rows for site/quantity alignment. No issue date is displayed; the report describes supplementary allocations in September 2025.

**Who is behind it.** The PATh computing team reports a collaboration with the Gitter lab using its protein-language model METL. This is a recipient/operator report on infrastructure feasibility, not an AI-safety project or programme-wide audit. The team has an interest in demonstrating the utility of HTCondor and Pelican.

## Facts

- Project NAIRR240335 received allocations at six sites. The table's Delta row is "11,500 GPU hours"; Bridges-2, Anvil and Expanse each list 1,500 GPU-hours, AWS lists $6,300 and Jetstream2 lists 86,016 SUs (Methodology, NAIRR allocations). Original recipient account; initial award date not stated. These heterogeneous units are not summed or converted. ^f1
- In "September of 2025" the project received an additional 2,000 GPU-hours at each of Bridges-2, Anvil and Expanse (NAIRR allocations, following paragraph). Original recipient account; these are extra awards, not measured consumption. ^f2
- The project reports "over 23,273 GPU hours" across 10 GPU models, involving 33 complete METL training runs and 1,266 epochs including ongoing training (Executive Summary). Original reported use across both OSPool and NAIRR resources; it cannot all be attributed to NAIRR allocations. Aggregate coverage end is not stated. ^f3

## Views

- The PATh team concludes that heterogeneous resources can support checkpointable model ensembles but identifies authentication-dependent annex renewal and site variability as obstacles to automation (Key Findings and workflow discussion). This is engineering experience from one workload, not a finding about frontier-scale distributed training. ^v1

## Summary

This report links a named NAIRR allocation to a concrete recipient workload and actual reported GPU use. It gives site-specific award amounts and then separately describes the resources consumed by its protein-model training experiments. Its dollar, service-unit and GPU-hour amounts refer to different systems and should remain in their original units.

The workload was designed to test whether one access point could manage training across heterogeneous computing sites, moving work between them at epoch boundaries. The reported results support that use case, while documenting practical costs of setup, authentication, monitoring and scheduling. The total GPU-hours include OSPool as well as NAIRR-backed sites; dividing them by the NAIRR awards would not produce a valid utilization rate. It is a useful implementation case for public research computing, with a life-science recipient field, rather than evidence of the amount of external AI-safety compute delivered.

## Key numbers

11,500 initial Delta GPU-hours; 1,500 each at three other GPU sites; $6,300 AWS; 86,016 Jetstream2 SUs; three later increments of 2,000 GPU-hours; over 23,273 GPU-hours reported across the combined experiment infrastructure (f1–f3).

## Methods and limits

Self-reported engineering results on protein-model ensembles. GPU types differ, no end date is stated, and the study's total use spans two resource programmes. The executive summary's 1,266 epochs includes ongoing runs, so it is not exactly 33 multiplied by 30 completed epochs.
