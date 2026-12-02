---
type: source
kind: webpage
title: "KPI"
author: ["NVIDIA"]
publisher: "NVIDIA Metropolis documentation, mdx-docs 2.1"
link: "https://docs.nvidia.com/mms/text/MDX_Multi_Camera_Tracking_KPI.html"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI surveillance cost and authoritarian control"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Multi-Camera Tracking KPI — NVIDIA

**Provenance.** Official workflow accuracy/performance documentation, found through DeepStream throughput searches. Read the entire KPI page. No publication date shown. On 2026-10-12 the full-text pass noted that the page footer does carry a revision date, "Last updated on Feb 03, 2026." Full text: Multi-Camera Tracking KPI - NVIDIA - Full text.

**Who is behind it.** NVIDIA grades its own models and hardware; commercial incentives favor performance. The page supplies configurations and accuracy limits, but no independent city deployment audit.

## Facts

- The perception table reports "15" 30-fps streams on L4, versus 21 on A100, with PeopleNet v2.6 and ReIdentificationNet v1.1 (Performance, Perception Microservice). As accessed 2026-10-12; original vendor measurements. ^f1
- Those measurements use scenes with "approximately 20 objects"; PeopleNet is INT8 and ReID FP16. The transformer pair reaches six streams on H100 (same section). As accessed 2026-10-12; original profiling. ^f2
- Accuracy evaluation uses "8 people", "7 cameras", "10 mins each"; v2.0/2.1 reports HOTA 62.910% and IDF1 88.195% (Accuracy). As accessed 2026-10-12; original small-dataset evaluation. ^f3

## Views

- NVIDIA warns about domain shift and dropped frames (Accuracy, Notes); no deployment reliability guarantee. ^v1

## Summary

This is a person-detection and re-identification benchmark, rather than a measure of the ability to understand intentions or exert control. Its output unit is a camera stream. The number of people living in a jurisdiction is not a throughput unit. Converting between them requires a coverage assumption, and overlapping views of the same person should not be counted as independent people watched.

**Library calculation and interpretation.** At the separately documented $0.80/L4-hour hosting price in [[Inference Endpoints Pricing - Hugging Face]], fifteen streams per device imply $0.0533 per camera-hour, or $467.20 per continuously processed camera-year. Assuming one camera per 100 residents gives $4.672 per resident-year and about 66,667 L4s for 100 million residents. Assuming one per 1,000 gives $0.4672 and about 6,667 devices. These are hypothetical allocations; neither assumption establishes comprehensive coverage.

The estimate is most useful as a sensitivity calculation. It should also require a reliability target appropriate to the downstream decision: a false association can have consequences even when aggregate tracking scores look good. The cost of a perception stage leaves room for additional analysis and human review, but provides no estimate of those stages. It cannot be substituted for the cost of maintaining an institution's power.

## Key numbers

- 15 L4 / 21 A100 streams; approximately 20 objects/scene (f1–f2).
- Derived 0.0667 L4-hours/camera-hour. Accuracy sample and scores: f3.

## Methods and limits

Vendor profiling; analytics services are profiled separately. Identity across cameras is not verified civil identity, and capacity is workload-dependent.
