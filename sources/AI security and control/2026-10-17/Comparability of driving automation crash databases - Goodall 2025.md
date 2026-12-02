---
type: "source"
kind: "paper"
title: "Comparability of driving automation crash databases"
author: ["Goodall, Noah J."]
issued: "2025-02"
publisher: "Journal of Safety Research"
link: "https://doi.org/10.1016/j.jsr.2025.01.004"
doi: "10.1016/j.jsr.2025.01.004"
arxiv: "2308.00645"
accessed: "2026-10-17"
license: "CC BY-NC-ND 4.0 (accepted manuscript inspected; published-version metadata gives Elsevier TDM terms)"
tier: 1
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Comparability of driving automation crash databases

**Provenance.** Read accepted manuscript via [arXiv2308.00645v2](https://arxiv.org/pdf/2308.00645v2); earlier repository title is *Comparability of Automated Vehicle Crash Databases*, while PDF/journal title matches DOI metadata. DOI bib verified. Cover June26,2024; arXiv revision March25,2025; journal February2025. Full text: Comparability of driving automation crash databases - Goodall 2025 - Full text.

**Who is behind it.** Virginia Transportation Research Council researcher; Virginia DOT sponsorship. Explicit conflict: “paid expert witness for the plaintiffs in litigation filed against Tesla” (p.15). Views do not necessarily represent Virginia policy. Peer-reviewed journal work; inspected text is its accepted manuscript.

## Facts
- Review covers “Five sources of DA crash data and three sources of human-driven crash data” (abstract,p.1), comparing inclusion thresholds, coverage, bias and exposure rather than estimating a single crash rate. Original comparative analysis. ^f1
- Approximately10% of L2 SGO records had engagement coded “Unknown, see Narrative” with the narrative redacted (§3.1,p.6). The manuscript does not provide an explicit cutoff/sample denominator for this percentage in that passage; do not attach it to the October2026 snapshot. Historical analysis predates third amendment. ^f2
- ADS analysis prints “283 unique ADS crash records” and “27 (8.2%)” with no injury/property damage (§3.2,p.7). **Internal arithmetic discrepancy:**27/283 is about9.5%, not8.2%. Retain source values but do not use8.2% as verified. Author’s narrative review suggests mixed no-damage, minor-damage and possibly miscoded cases. ^f3
- California OL316 includes crashes of permitted vehicles regardless of autonomous/conventional mode; mode-at-crash does not establish time since disengagement (§3.3,pp.7–8: “No information is provided for precisely when”). This is the paper’s description of the historical regime, not2026 requirements. ^f4

## Views
- Goodall argues incomplete exposure, uncertain engagement and differing severity thresholds make direct database comparisons unreliable; national mileage/time-in-motion data, public EDR measures and standardized severity definitions would improve usability (§§6–7,pp.13–15). ^v1

## Summary
The paper separates collected records from a defensible safety comparison. NHTSA’s L2 stream depends on manufacturers learning of qualifying events and does not supply an exposure denominator. California supplies testing mileage but includes both manual and automated operation in collision records. Police databases omit many minor crashes and use variable reporting thresholds. These differences cannot be repaired by treating all reported collisions as one common outcome. Recommendations emphasize objective severity and automation-state data alongside exposure.

## Key numbers
-5 automation sources/3 conventional sources; historical approximate10% engagement-unknown plus narrative-redacted statistic; ADS283/27/8.2% passage internally inconsistent.

## Methods and limits
Comparative methodological review with illustrative data checks; no event census, national capture rate or causal estimate of reporting’s effect on harm. Human-crash under-reporting estimates cited elsewhere in the paper concern different datasets and must not be relabeled as SGO omission rates. No values from flattened tables were relied on here.
