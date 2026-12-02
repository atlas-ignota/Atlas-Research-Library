---
type: source
kind: post
title: "Considerations and Limitations for AI Hardware-Enabled Mechanisms"
author: ["Heim, Lennart"]
issued: 2024-03-10
publisher: "Lennart Heim"
link: "https://blog.heim.xyz/considerations-and-limitations-for-ai-hardware-enabled-mechanisms/"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI accelerator lifetimes, reuse and replacement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Considerations and Limitations for AI Hardware-Enabled Mechanisms

**Provenance.** Found by tracing the Heim (2024a) citation in Scher and Thiergart's verification report. Read the complete primary post and visually inspected its original Figure 2; no underlying model code or numerical parameter list was located in the post.

**Who is behind it.** Heim is a coauthor of RAND's hardware-governance working paper, which he discloses here. This is personal policy analysis, not a fleet survey or peer-reviewed stock estimate; individual-post funding is unstated.

## Facts

- Figure 2 measures "Share of World Datacenter AI Compute" against years since V100 release. Its marked current point at year six assigns approximately 3.0% to pre-V100, 12.9% V100, 43.0% A100 and 41.0% H100. As of March 2024; original illustrative model, labels visually checked. The named world denominator is represented by NVIDIA generations; it is not an audited all-vendor inventory. ^f1
- The caption warns that "numerical values are approximations" (Figure 2). As of March 2024; original qualification of a projection based on performance improvements and extrapolated NVIDIA revenue. ^f2

## Views

- Heim argues that slower hardware progress can delay new-chip governance and leave exploitable legacy capacity (§III). Footnote 7 suggests replacing unrestricted hardware under an agreement. No confidence interval or replacement programme is specified. ^v1

## Summary

The relevant contribution is a generation-share projection and a warning about retained legacy capacity. The plot displays performance-weighted capacity rather than physical chip counts or executed FLOP/s. It does not state an H100-equivalent conversion, retirement distribution, resale model, retrofit uptake, or published dates for 50% and 90% safeguarded coverage.

## Key numbers

- The marked generation shares are in f1; they describe the illustration's current point, not a measured 2026 fleet.

## Methods and limits

A rising share of newer hardware need not mean old hardware disappeared. Reading a safeguard-coverage date from this chart would require identifying which generations carry it and validating the missing stock and adoption assumptions. No such calculation is supplied here. The archive of the chart was inspected only as evidence; working image remains in the run's downloads folder.
