---
type: source
kind: report
title: "Resilience Metrics for the Electric Power System: A Performance-Based Approach"
author: ["Vugrin, Eric", "Castillo, Andrea", "Silva-Monroy, Cesar"]
issued: 2017-02-01
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "http://dx.doi.org/10.2172/1367499"
doi: "10.2172/1367499"
report-number: "SAND2017-1493"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Critical grid asset selection and restoration targets"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Resilience Metrics for the Electric Power System: A Performance-Based Approach

**Provenance.** Sandia publisher record and original authored report read through a [Secure the Grid mirror](https://securethegrid.com/wp-content/uploads/2020/01/Sandia-National-Labratories-Feb.-2017.pdf). Official OSTI/old Sandia PDF routes failed. Read cover, sections 3.1–3.7 and use-case qualifications. Publisher metadata calls Castillo Andrea and dates publication January 31; report cover says Anya and Printed February. `bib` on the DOI (2026-10-12, claude-1 fulltext pass) verified the fields above: it gives "Castillo, Andrea", 1 February 2017, and OSTI as publisher, and its title ends with a stray full stop, omitted here. Sandia's publication page is https://www.sandia.gov/research/publications/details/resilience-metrics-for-the-electric-power-system-a-performance-based-approa-2017-02-01/; `bib` lists an open copy at https://www.osti.gov/servlets/purl/1367499. Full text: Resilience Metrics for the Electric Power System - A Performance-Based Approach - Full text. On 2026-10-12 the full-text pass fetched that OSTI copy (SAND2017-1493, 49 PDF pages, "Approved for public release; further dissemination unlimited"), checked the three quotes and their section and page references (Table 2 in section 3.2 on p.19; section 4.6 on p.40; section 3.1/Figure 1) against it and found them correct.

**Who is behind it.** Sandia energy/resilience researchers; government-sponsored laboratory report. Mirror host advocates grid security but did not author this work. The report separates illustrative modelling from empirical evidence.

## Facts

- Proposed metrics include "Critical services without power for more than N hours" (section 3.2, consequence table). Original method, printed February 2017. ^f1
- Tesla Electric examples are "hypothetical and not intended to represent any specific utilities" (Additional Discussion, p.40). Original limitation, same edition; example numbers are not observed utility outcomes. ^f2
- RAP has seven steps, beginning with "Define Resilience Goals" (Figure 1/section 3.1). Original procedural design, printed February 2017; not an empirical count of facilities. ^f3

## Views

- Vugrin, Castillo and Silva-Monroy propose consequence-based resilience assessment incorporating hazards, disruption, recovery and uncertainty (section 3). Methodological recommendation; no universal performance confidence. ^v1

## Summary

The Resilience Analysis Process ties disruption to power delivery over time and then to chosen human/service consequences. It permits historical data or system models and separates recovery schedules from electrical-system behaviour (sections 3.4–3.6).

Library inference: this supplies the missing bridge between a static asset ranking and a duration-based mandate. Assess a proposed loss set, model feasible repair/restart sequences, and measure when the declared service target becomes sustainable. Repeat with different resource and control availability assumptions.

A useful screen would rank how much losing or protecting a dependency changes those outcomes, rather than treating voltage or centrality as sufficient. Keep scenario outcomes and uncertainty visible instead of collapsing them into one national criticality score. The report's illustrative numbers should be excluded from any empirical justification for 1,500 assets or 72 hours.

## Key numbers

- Seven RAP steps (section 3/Figure 1); procedural count.
- No empirical national asset total or validated 72-hour threshold.

## Methods and limits

Flexible consequence modelling with hypothetical demonstrations. Quality depends on hazard, repair and operations models; hostile cyber scenarios require additional input evidence.
