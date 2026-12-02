---
type: "source"
kind: "report"
title: "Load Loss Threshold Analysis"
author: ["Hinojosa, Luis"]
issued: "2025-05-16"
publisher: "ERCOT"
link: "https://www.ercot.com/files/docs/2025/05/19/Large_Load_Loss_Analysis_051625_LLWG.pptx"
accessed: "2026-10-14"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Load Loss Threshold Analysis

**Provenance.** Original May 2025 operator presentation, cited by NERC's guideline, and its [December 11 update](https://www.ercot.com/files/docs/2025/12/10/Large_Load_Loss_Analysis_121125_LLWG.pptx), cited by ERCOT's June 2026 market notice. Both PPTX files were read after extracting slide XML; chart/table text was extracted, not visually digitized. These are versions of the same analysis, kept in one note.

**Who is behind it.** ERCOT Operations Analysis/Planning staff, using participant dynamic models to set operating limits. Operational authority is high, but results are conditional simulations.

## Facts
- May used a constrained March 12, 2024 overnight snapshot, applying a four-cycle fault and studying roughly 1–4 GW load loss over 20 seconds. Quote: "20 second duration" (May slide 3). As reported 2025-05-16; original modeling exercise. ^f1
- May proposed about 2,600 MW for frequency, with lower local voltage limits. Quote: "2,600 MW" (May slide 7). As of May, original study conclusion rather than observed failure. ^f2
- December corrected logic that disabled zero-output storage frequency response and revised problematic models. Quote: "disabled Energy Storage Resources" (December slide 4). As reported 2025-12-11; original model audit. ^f3
- The corrected study identified 3,200 MW and about 60.38 Hz for that scenario. Quote: "3,200MW" (December slide 5). As of December, original updated simulation. ^f4

## Views
- ERCOT recommends varying inertia and downward response to construct conditional limits, and exploring downward fast frequency response (December slides 2,6). ^v1

## Summary
The revision is a useful warning against treating an engineering threshold as a physical constant. The same grid risk looked materially worse when idle batteries were incorrectly prevented from absorbing power. Local voltage constraints can also bind before a system frequency criterion does. The updated 3.2-GW figure informs June 2026 monitoring; the older 2.6-GW value should not be presented as current without its date.

## Key numbers
- May ~2.6 GW / 60.4-Hz criterion; December ~3.2 GW (slides cited above). Threshold depends on online mix, inertia, footroom and models.

## Methods and limits
- Dynamic simulations, not a field load-shedding experiment or a universal safe-loss guarantee. May's local voltage and RoCoF findings were explicitly preliminary; updated frequency modeling does not by itself resolve all local constraints.
