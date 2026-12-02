---
type: "source"
kind: "report"
title: "2019 Accelerate State of DevOps Report"
author: ["Forsgren, Nicole","Smith, Dustin","Humble, Jez","Frazelle, Jessie"]
issued: "2019"
publisher: "DORA and Google Cloud"
link: "https://dora.dev/research/2019/dora-report/2019-dora-accelerate-state-of-devops-report.pdf"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Incident-response exercises and verified corrective action"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# 2019 Accelerate State of DevOps Report

**Provenance.** Read printed pp. 7–10, 45–47 and 77–80 in the primary report, following its disaster-recovery discussion. [Publisher landing page](https://research.google/pubs/2019-accelerate-state-of-devops-report/) and [survey questions](https://dora.dev/research/2019/questions/) identify the same research programme; the latter was located but not read in this run.

**Who is behind it.** DORA/Google Cloud research: Forsgren, Smith and Humble then worked at Google; Frazelle was an independent consultant. Relevant research expertise alongside DevOps advocacy and Google's cloud-business interest.

## Facts

- The 2019 sample was "almost 1,000" individuals (p. 7); 31,000 describes six years cumulatively. Original survey, 2019. ^f1
- "Only 40%" reported at least annual production-infrastructure recovery testing (p. 46): disruptive simulations, infrastructure failover or application failover. Original self-reported survey, 2019. ^f2
- Creating and implementing exercise action items was associated with being "1.4 times more likely" to belong to the elite performance group (p. 47). Original association, 2019; not a 40% recovery-time improvement. ^f3
- Method is "cross-sectional, theory-based" (p. 77), using snowball recruitment. Original methodological disclosure, 2019. ^f4

## Views

- Authors recommend exercises and action-item follow-through; they interpret cross-team participation as revealing neglected dependencies (pp. 46–47). No experiment-based confidence in causation is stated. ^v1

## Summary

The report supplies rare cross-organization empirical evidence alongside operator case studies. It asks specifically about production recovery tests, but observes associations rather than linked exercise-to-incident outcomes.

## Key numbers

- Almost 1,000 respondents; 40% annual testing; 1.4× elite-group association (locations above).

## Methods and limits

- Nonprobability, self-reported sample likely biased toward DevOps-familiar teams (pp. 77–78). No per-item denominator, confidence interval for the 1.4× association, exercise defect rate or later-outage causal estimate is published in the read sections. Elite is a composite delivery-performance category.
- Flattened p. 45 table cells were not visually checked; no cell-specific percentages are used here.
